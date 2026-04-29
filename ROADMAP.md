# Roadmap

What's shipped, what's in flight, what's deliberately not on the list.

This file is durable but not exhaustive. Specific in-flight work is sketched here; concrete commit-level state lives in the component repos.

---

## v2 — End-to-end encryption (current)

**Status: shipped and definitional.**

The coordinator has no path to plaintext. Encryption happens in the customer's SDK using customer-held keys; the coordinator stores object metadata, placement records, and payment ledgers but never material that could decrypt content. The KMS-style wrap/unwrap design from earlier system iterations has been removed entirely; there is no escrow, no recovery service, no operator-side decryption path.

This is the current network's posture. Customers running on v2 today: ✓.

---

## v3 — No unilateral coordinator authority over user data (in flight)

**Status: partially shipped; full delivery in progress.**

The principle: a coordinator-issued instruction to delete or modify customer data is not legitimate without a customer signature on it. This formalizes what should already be true — customers, not operators, own their data.

Subprojects:

### Customer-signed deletes
Replace coordinator-authorized deletes with customer-signed delete attestations. The customer's SDK signs a delete request with their account key; the coordinator forwards the signed request to providers; providers verify the signature locally before unlinking. The coordinator never holds the authority to delete on its own — it can only relay and acknowledge.

The provider-side verification (Phase 1 of the retention-authority work) is code-complete in the provider codebase and pending deployment. The coordinator-side authorization model is being rewritten to remove the legacy coord-signed delete path.

### Provider-side garbage collection of non-contracted data
The economic model pays providers on paid-tier customer data they can prove they're holding. Non-contracted data (testdrive accounts, expired subscriptions, anonymous uploads if any) earns nothing. The provider should be able to set its own retention window for non-contracted data and clean it up locally when the window expires — without coordinator involvement.

This respects the v3 principle (the provider acts on its own hardware on its own schedule) while giving operators a way to keep their footprint to data that's actually paying. Configuration target: a single retention duration in the provider config file. In design.

### Sovereign recovery formalization
A customer with their account key, their recovery manifest, and any one live provider holding their data should be able to recover that data without coordinator involvement. A working version of this exists for v2; v3 formalizes the protocol and extends it to include delete authorization paths that don't depend on coordinator availability.

### Reconciliation service
Closes the gap between what the coordinator thinks providers hold and what they actually hold. Detects three failure modes: phantom uploads (registered but never landed on any provider), under-replicated objects (fewer holders than the customer's replication factor), and verified-but-data-gone (coordinator's record diverged from provider reality). Steps 1–3c are deployed; steps 4–9 are in flight. The provider-side replication client is the gating piece.

---

## What's not on the roadmap

Some things are deliberately not on the list, and won't be added without rewriting the design from the principles up:

- **Coordinator-side decryption**, including for "compliance" or "moderation" or "lawful access." The architecture is designed to make this impossible. We aren't going to ship a workaround.
- **Mandatory KYC at the protocol layer.** Account-level identity exists for billing; it isn't a network-wide identity system. Operator and customer identities are separable.
- **Bandwidth bonuses, uptime bonuses, referral payouts.** The two revenue streams (per-pass storage credit + customer egress) are intentional. Adding more dimensions creates gameable surface area.
- **A `storage_time` or "trust-me" payment mode.** Pay-for-verified-storage is the differentiator. We don't pay for unverified holding.
- **Public buckets / unencrypted upload mode.** End-to-end encryption is mandatory by design.

---

## How decisions are made

Architectural decisions are anchored to the two principles in [ARCHITECTURE.md](ARCHITECTURE.md). Proposed changes that would weaken either principle get rejected at design time, before they're implemented, regardless of how convenient they would be.

In practice this means: no design that puts the coordinator in the key-handling path; no design that grants the coordinator unilateral authority over customer data; no design that makes the coordinator a bottleneck for customer data recovery.

When a proposal sits adjacent to those principles without violating them, it's evaluated on operator economics (does it make providers more or less aligned with customer interests?) and on simplicity (does it remove protocol surface area or add it?). Adding surface area requires a clear case; removing it usually doesn't.
