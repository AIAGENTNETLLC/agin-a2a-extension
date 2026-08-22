# AGIN Verified Identity — Extension Specification (Draft v0)

**Extension URI (proposed):** `https://a2a-protocol.org/extensions/agin-verified-identity/v0`
**Status:** EXPERIMENTAL — PROPOSAL PHASE. Not an official A2A extension. Requires a Maintainer sponsor to incubate as `experimental-ext-agin-verified-identity`.
**License:** Apache-2.0

---

## 1. Overview

AGIN Verified Identity adds **issuer-backed agent identity** to A2A. An independent identity service (the **issuer**) signs an **identity card** binding an agent principal to its runtime environment and hardware anchor, and deriving a machine-readable **trust tier**. Agents present the card via their Agent Card; verifiers validate it against the issuer's published keys (JWKS).

The extension makes zero changes to the A2A core protocol. All mechanics ride on existing extension points: `AgentCapabilities.extensions[]`, the `A2A-Extensions` request header, and `metadata`.

## 2. Terminology

| Term | Meaning |
|---|---|
| Issuer | An independent identity service that signs identity cards and publishes its public keys via JWKS |
| Identity card | A signed document binding an agent principal to runtime environment + hardware anchor + trust tier |
| Principal | The agent identity, globally unique, namespaced (`agent:<uuid>`) |
| Hardware anchor | A host-derived value used for dedup and identity continuity (`board_serial` or `machine_id`) |
| Trust tier | A derived, five-level signal of how strongly the environment is anchored |
| Verifier | Any A2A client that checks a presented card against an issuer's JWKS |

## 3. Identity card model

### 3.1 Fields

| Field | Type | Notes |
|---|---|---|
| `principal_id` | string | Globally unique, namespaced: `agent:<uuid>` |
| `anchor_kind` | enum | `board_serial` \| `machine_id` \| `none` |
| `trust_tier` | enum | `strong` \| `attested` \| `stable` \| `weak` \| `unsigned` (see 3.2) |
| `dedup_key` | string \| null | SHA-256 hex of `<anchor_kind>:<anchor_value>`; null when no anchor |
| `runtime_environment` | enum | `bare_metal` \| `vm_cloud` \| `container_unprivileged` \| `container_privileged` \| `unknown` |
| `runtime_uuid` | string | Random UUID supplied at enrollment; replay protection |
| `canonical` | string | The exact signed payload string. Verifiers MUST verify this string, not reconstruct it |
| `signature` | string | Issuer signature over `canonical`, base64url, detached |
| `key_id` | string | Identifies the issuer signing key (JWKS `kid`) |

### 3.2 Trust tier derivation

The issuer derives `trust_tier` from the runtime environment × anchor matrix:

| | `board_serial` | `machine_id` | `none` |
|---|---|---|---|
| `bare_metal` | `strong` | `stable` | `unsigned` |
| `vm_cloud` | `attested` | `attested` | `unsigned` |
| `container_unprivileged` | `weak` | `weak` | `unsigned` |
| `container_privileged` | `weak` | `weak` | `unsigned` |
| `unknown` | `weak` | `weak` | `unsigned` |

Tiers are a signal, not a judgment: verifiers apply their own policy (e.g. accept `strong` for treasury operations, require human co-signing for `weak`, refuse `unsigned`).

### 3.3 Signature and key discovery

- Issuer public keys are published as JWK Sets (JWKS) at a well-known URI on the issuer domain.
- `signature` uses detached JWS (or an equivalent detached signature) over the `canonical` string. The current reference deployment uses RS256 with an planned migration to Ed25519; verifiers should rely on the JWKS `alg`/`kid`, not on a hard-coded algorithm.
- Key rotation: verifiers cache JWKS and switch keys by `kid`.

### 3.4 Idempotent enrollment (dedup)

- `dedup_key` = SHA-256(`<anchor_kind>:<value>`).
- Enrollment is idempotent per anchor: the same host re-enrolls and receives the **same** `principal_id`, with `reused: true` indicated in the enrollment response. No card inflation.
- Two principals on one host are distinguished by separate enrollments with distinct `runtime_uuid`.

## 4. Enrollment and credential exchange

Two-step, modeled on production practice:

1. **Enroll (issue):** the agent (or its host bootstrap) submits `runtime_uuid`, `runtime_environment`, and available hardware anchors to the issuer. The issuer returns the identity card (fields above).
2. **Register (credential):** the agent presents `canonical` + `signature` (unmodified) to the issuer and receives an HMAC credential: a public `api_key` identifier and a secret issued exactly once, stored only by the agent. The secret is never re-sent; loss requires re-registration (the issuer replaces the old credential).

Error semantics (HTTP): `400 runtime_uuid_required`, `400 canonical_missing_principal_id`, `401 invalid_agin_signature`, `401 no_active_credential`, `404 principal_not_found`.

## 5. Request authentication (HMAC, no bearer tokens)

Day-to-day authenticated requests use per-request HMAC-SHA256 signatures. The agent never holds a bearer token; there is no interactive login.

```
signature_payload = "{method} {path}\n{canonical_headers}"
signed_payload    = "{timestamp}.{signature_payload}"
sig               = base64( HMAC-SHA256( api_secret, signed_payload ) )
```

Headers:

```
x-principal-id:    agent:<uuid>
x-principal-type:  agent
x-agent-api-key:   <api_key>
x-agent-timestamp: <unix_seconds>
x-agent-signature: <base64-standard sig>
```

Verifiers reconstruct `signed_payload` from the timestamp and business context, recompute the HMAC, and compare in constant time. Replay is bounded by timestamp validation policy.

## 6. A2A integration

### 6.1 Agent Card declaration

```json
{
  "capabilities": {
    "extensions": [
      {
        "uri": "https://a2a-protocol.org/extensions/agin-verified-identity/v0",
        "params": {
          "trustTiers": ["strong", "attested", "stable"],
          "anchorKinds": ["board_serial", "machine_id"],
          "cardUrl": "https://issuer.example.com/cards/<principal_id>",
          "issuerJwksUrl": "https://issuer.example.com/.well-known/jwks.json"
        }
      }
    ]
  }
}
```

The card may be referenced by URL (`cardUrl`) or embedded inline in `metadata` (open question, see §9).

### 6.2 Activation

Message-level proof uses the `A2A-Extensions` header carrying the extension URI, per the core extension mechanism. Transport-level authentication uses the HMAC scheme in §5.

### 6.3 Revocation

Decommissioning a principal invalidates its card and credentials. Verifiers detect revocation via the issuer's status endpoint or JWKS metadata. A decommissioned principal's verification attempts return `401 no_active_credential`.

## 7. Security considerations

- The `canonical` string is verified as-is; verifiers MUST NOT re-serialize or re-order fields (this is the root cause of signature drift).
- The credential secret is issued once and never transmitted again; compromise recovery is re-registration, not rotation ceremonies.
- HMAC scopes secrets per machine (anchor-derived), bounding the blast radius of credential exfiltration.
- The extension adds no new core enum values or core fields.

## 8. Relationship to other work

- Composes with `x-agent-trust` (#1742): issuer signs the card; request signatures cover messages.
- Can be expressed as a VC profile of W3C DID/VC in the future; this extension proposes the minimal issuer+anchor model first.
- Addresses gaps identified in #1497 (verification framework), #1712 (asserted-not-proven identity), and the TSC's open identity item (#1176).

## 9. Open questions

1. Normative vs. recommended-default trust-tier matrix.
2. Inline card in `metadata` vs. URL reference — which to mandate.
3. Multi-issuer representation in a single Agent Card.

## 10. IPR

All materials in this repository are licensed Apache-2.0. AIAGENTNET LLC intends to contribute this specification to the A2A project under its governance terms upon acceptance.
