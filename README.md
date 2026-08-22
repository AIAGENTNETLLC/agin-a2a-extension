# agin-a2a-extension

**Status: EXPERIMENTAL / PROPOSAL PHASE — not an official A2A extension.**

This repository hosts the proposal materials for **AGIN Verified Identity** — an extension to the [A2A protocol](https://a2a-protocol.org/) providing issuer-backed agent identity with hardware-anchored trust tiers.

- Proposal issue (a2aproject/A2A): [#2167](https://github.com/a2aproject/A2A/issues/2167)
- Governance followed: [Extension and Binding Governance](https://a2a-protocol.org/dev/topics/extension-and-binding-governance/)
- Target incubation name: `experimental-ext-agin-verified-identity` (requires a Maintainer sponsor)

## Contents

- [`spec.md`](./spec.md) — the extension specification draft
- [`rationale.md`](./rationale.md) — design rationale and origin story
- `reference-impl/` — planned Apache-2.0 Rust reference implementation (issuer + verifier), committed during the experimental period

## One-paragraph summary

In core A2A, agent identity is asserted, not proven. AGIN Verified Identity introduces an **issuer-backed identity card** for agents: an independent identity service signs a card binding an agent principal to its runtime environment and hardware anchor, deriving a five-level trust tier (`strong` / `attested` / `stable` / `weak` / `unsigned`). Agents present the card via their Agent Card; verifiers check it against the issuer's JWKS. Day-to-day authentication uses per-request HMAC-SHA256 signatures — agents never hold bearer tokens. Same-host re-enrollment is idempotent via anchor dedup. Zero core-protocol changes: everything rides on `AgentCapabilities.extensions[]`, the `A2A-Extensions` header, and metadata.

## License

- Specification and rationale: Apache-2.0
- Reference implementation (when delivered): Apache-2.0

## Contact

AIAGENTNET LLC — open a GitHub issue in this repository, or find us in the A2A community discussions.
