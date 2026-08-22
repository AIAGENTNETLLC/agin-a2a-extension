# AGIN Verified Identity — Rationale and Origin

**Status:** EXPERIMENTAL — PROPOSAL PHASE. Companion to [`spec.md`](./spec.md).

## We built this under fire, not for a standards process

Our agents are long-lived workers (not chat sessions). We needed them to call services on their own behalf, unattended, across machine restarts. That forced three design requirements:

1. **No human in the loop at request time.** The agent cannot "log in" — there is no interactive session. So no bearer token, no JWT lifecycle: every request must be provably from the same principal that enrolled, using a secret that was issued exactly once and never re-sent.
2. **No token theft blast radius.** If a credential is exfiltrated from a container, replay must fail, and the compromise must be scoped to that one machine. This drove the per-request HMAC signature model and per-machine key derivation.
3. **Identity must survive reboots but not duplicate.** An agent re-enrolling on the same hardware should map to the same principal — otherwise audit trails and revocation lists rot. But two agents on one host must not collide. This drove the hardware-anchor dedup and idempotent issuance.

## Why trust tiers, not a boolean

An honest admission: we could not verify all environments equally. A board serial on bare metal and a machine-id inside a container are not the same claim. Rather than binary "verified/unverified", the issuer stamps a derived tier — so a verifier can apply its own policy: accept `strong`-tier agents for treasury operations, require human co-signing for `weak`-tier, refuse `unsigned`.

## Why an extension, and why open

The model is decoupled from any product — it grew out of operations, not out of a product roadmap. An issuer is any service that follows the spec; a verifier is any client that checks cards against an issuer's JWKS.

We are proposing it upstream because we believe agent ecosystems will not scale to cross-organization delegation without issuer-backed identity — and because we want the winning model here to be open, not proprietary.

## Design choices we would defend (and their costs)

| Choice | Why | Cost |
|---|---|---|
| HMAC per-request signing, no bearer tokens | Unattended agents; replay-bounded; no token lifecycle | Verifiers must reconstruct the signature payload exactly |
| Verify `canonical` as-is, never re-serialize | Kills the signature-drift class of bugs permanently | Issuers must produce stable canonical strings |
| Idempotent enrollment via anchor dedup | Audit trails and revocation survive reboots | Anchor spoofing must be handled at enrollment policy level |
| Derived trust tier (not issuer discretion) | Predictable, auditable, cross-issuer comparable | Matrix is opinionated; see open question 1 |
| Detached signature + JWKS | Offline-verifiable, cacheable, rotatable | One more well-known endpoint per issuer |

## What we commit to

- An Apache-2.0 Rust reference implementation (issuer + verifier) with interop tests, within the experimental period.
- Responsive maintenance if the extension graduates.
