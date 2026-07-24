# Obsideo Drive

End-to-end encrypted decentralized object storage with verifiable persistence. Customers hold their own keys; independent operators store ciphertext on hardware they own; payment goes only to providers who can cryptographically prove they're still holding what they claim.

This repository is the canonical reference for the protocol and architecture. It does not contain implementation code — that lives in the component repos linked below.

---

## What problem this solves

Centralized object storage works, but you trust the provider with your data and your keys. Decentralized storage networks usually go halfway: your data is on independent operators, but somewhere in the design there's still a key-management service, an admin override, or a kill switch that puts the operator in a position to read or destroy what you uploaded.

Obsideo Drive eliminates that. Encryption happens client-side using customer-held keys — the network's coordinator is *architecturally incapable* of reading your data, not just contractually disinclined. Storage providers hold ciphertext and can prove they're still holding it through a continuous challenge protocol. They are paid only on data they can prove. There is no escrow, no recovery service, no operator backdoor.

---

## How it fits together

Three components, one per repository:

| Component | Role | Code |
|---|---|---|
| **Coordinator** | Allocates placements; runs the verification challenger; settles per-cycle payments to providers; tracks accounts and quotas. Never on the data path; never sees keys or plaintext. | private (being open-sourced incrementally) |
| **Storage provider** | Holds ciphertext on operator-owned hardware. Serves uploads/downloads against coordinator-issued tokens. Responds to challenges with merkle proofs. | [obsideo-provider](https://github.com/Regan-Milne/obsideo-provider) — public, Go |
| **SDK** | Generates keys client-side. Encrypts before upload. Manages recovery manifests. Signs delete requests (v3). | being open-sourced — `@obsideo/sdk` |

---

## Where to go next

- **[ARCHITECTURE.md](ARCHITECTURE.md)** — design principles, encryption model, challenge protocol, payment model, threat model. Start here if you want to understand how it actually works.
- **[ROADMAP.md](ROADMAP.md)** — what's shipped (v2), what's in flight (v3), and what's explicitly out of scope.

If you want to run a storage provider, see the operator setup in the provider repo. If you want to evaluate the protocol's security properties, the architecture doc has the threat model.

---

## Status

**v2 (current):** End-to-end encryption is shipped and definitional, in two modes: managed (the SDK encrypts client-side) and external (the customer's own E2EE layer encrypts; shipped 2026-05). The coordinator has no path to plaintext in either mode.

**v3 (in flight, partially shipped):** Removing residual coordinator authority over user data. Shipped so far: the coordinator's administrative delete path was removed in production on 2026-07-23 (deletes are authorized only by the customer's account credentials), and provider-side garbage collection of non-contracted data is live on the fleet. Still in flight: fully signature-gated deletes, durable coordinator-independent recovery (a bounded evacuation path ships today), and provider-signed challenge responses. See [ROADMAP.md](ROADMAP.md) for current state per item.

This is alpha software running a small live network. Operators and customers are real; data is real; the design surface is still moving in a few corners (notably the v3 signature-gated delete scheme and proof attributability). Where things are unsettled, the docs say so explicitly, and the live service surfaces (obsideo.io/terms, obsideo.io/llms.txt, obsideo.io/agents.md) state current limitations in plain language.

Docs freshness note: this repository is updated in batches. The dated statements above were verified against the deployed production system on 2026-07-24.

---

## Project links

- Provider source: <https://github.com/Regan-Milne/obsideo-provider>
- Coordinator: API documented in [ARCHITECTURE.md](ARCHITECTURE.md); code being open-sourced
- SDK: package `@obsideo/sdk`; being open-sourced
- Operator chat: Telegram (DM Reg for the link)

---

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). Implementation code in the linked repositories has its own licenses; see those repositories.
