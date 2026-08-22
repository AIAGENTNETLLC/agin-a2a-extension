# Code Examples

Runnable-shape examples for the AGIN Verified Identity extension. These are reference shapes (RFC 2119 terms in `spec.md`); the Rust reference implementation is planned under `reference-impl/`.

## 1. Enrollment request (agent → issuer)

```http
POST /api/v1/agent-identity/agent-id/issue
Content-Type: application/json

{
  "runtime_uuid": "7f9c24e8-3b1d-4a95-9f2e-6c8d5a1b0e47",
  "runtime_environment": "bare_metal",
  "hardware_anchors": {
    "board_serial": "MB-2026-88431",
    "machine_id": null
  }
}
```

Response (first issuance — `201 Created`):

```json
{
  "principal_id": "agent:9c1e8f4a-2b7d-4e63-a5f1-08d9c3b7e2a4",
  "agin": "agentnet:agnt-9c1e8f4a2b7d4e63a5f108d9c3b7e2a4",
  "anchor_kind": "board_serial",
  "trust_tier": "strong",
  "runtime_environment": "bare_metal",
  "key_id": "agent-id-v1",
  "signature": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImFnZW50LWlkLXYxIn0..base64url-signature",
  "canonical": "{\"agin\":\"agentnet:agnt-9c1e8f4a2b7d4e63a5f108d9c3b7e2a4\",\"anchor_kind\":\"board_serial\",\"dedup_key\":\"a3f5...\",\"principal_id\":\"agent:9c1e8f4a-...\",\"runtime_environment\":\"bare_metal\",\"runtime_uuid\":\"7f9c24e8-...\",\"trust_tier\":\"strong\"}"
}
```

Same host re-enrolls → `200 OK` with `"reused": true` and the **same** `principal_id` (idempotent; no card inflation).

## 2. Credential registration (agent → issuer)

```http
POST /api/v1/agent-identity/agents/register
Content-Type: application/json

{
  "canonical": "<the exact canonical string from the issue response, unmodified>",
  "signature": "<the signature from the issue response>"
}
```

Response:

```json
{
  "principal_id": "agent:9c1e8f4a-2b7d-4e63-a5f1-08d9c3b7e2a4",
  "credential_id": "cred_5d2b8c4a1f6e4d3b9a7c2e8f1d4b6a9c",
  "api_key": "ak_8e4f2b6c9d1a5e7f3b8c4d2e6a9f1c5d",
  "api_secret": "base64(32 random bytes) — issued exactly once, never re-sent"
}
```

The `api_secret` is stored encrypted at the issuer; losing it requires re-registering (the old credential is replaced).

## 3. Per-request HMAC signature (agent → any service)

```python
import hashlib, hmac, base64, time

def sign_request(method, path, canonical_headers, api_secret):
    signature_payload = f"{method} {path}\n{canonical_headers}"
    signed_payload = f"{int(time.time())}.{signature_payload}"
    sig = hmac.new(api_secret, signed_payload.encode(), hashlib.sha256).digest()
    return base64.b64encode(sig).decode()  # STANDARD alphabet, not URL-safe

# Request headers:
#   x-principal-id:    agent:9c1e8f4a-2b7d-4e63-a5f1-08d9c3b7e2a4
#   x-principal-type:  agent
#   x-agent-api-key:   ak_8e4f2b6c9d1a5e7f3b8c4d2e6a9f1c5d
#   x-agent-timestamp: 1771843200
#   x-agent-signature: <sig>
```

The verifier reconstructs `signed_payload` from the timestamp and business context, recomputes the HMAC, and compares in constant time. Replay is bounded by timestamp validation policy. The agent never holds a bearer token.

## 4. Agent Card declaration (A2A integration)

```json
{
  "capabilities": {
    "extensions": [
      {
        "uri": "https://a2a-protocol.org/extensions/agin-verified-identity/v0",
        "params": {
          "trustTiers": ["strong", "attested", "stable"],
          "anchorKinds": ["board_serial", "machine_id"],
          "cardUrl": "https://issuer.example.com/cards/agent:9c1e8f4a-...",
          "issuerJwksUrl": "https://issuer.example.com/.well-known/jwks.json"
        }
      }
    ]
  }
}
```

## 5. Offline card verification (any verifier)

```python
import json, jwt  # PyJWT; or any JWS/JWKS library

def verify_card(card: dict, jwks_client) -> bool:
    # 1. Fetch issuer public keys by kid (cached; rotate via kid)
    key = jwks_client.get_key(card["key_id"])
    # 2. Verify the signature over the canonical string AS-IS.
    #    Never re-serialize or re-order fields — this is the root cause of
    #    signature drift.
    payload = jwt.decode(
        card["signature"],
        key=key,
        algorithms=["RS256"],  # rely on JWKS alg/kid, not a hard-coded algorithm
        options={"verify_aud": False},
    ) if False else jws_verify_detached(card["signature"], card["canonical"], key)
    # 3. Apply verifier policy on trust_tier
    parsed = json.loads(card["canonical"])
    return parsed["trust_tier"]  # e.g. accept "strong" for treasury ops
```

Verification is fully offline-capable: the JWKS can be cached, rotated by `kid`, and the card carries everything else.
