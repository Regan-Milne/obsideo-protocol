# Roadmap

What's shipped, what's in flight, what's deliberately not on the list.

This file is durable but not exhaustive. Specific in-flight work is sketched here; concrete commit-level state lives in the component repos.

Last updated: 2026-07-24. If a date-stamped claim below disagrees with the live service surfaces (obsideo.io/terms, obsideo.io/llms.txt), the more recently dated source wins and this file needs a refresh.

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

### Delete authority (milestone shipped 2026-07-23; signature scheme still in flight)
**Shipped:** the coordinator's administrative object-delete path has been removed entirely (deployed to production 2026-07-23 and verified: the admin delete route no longer exists). Deletes are authorized only by the customer's account credentials. The platform cannot destroy a live customer object unilaterally.

**Still in flight:** the full customer-signed delete scheme, where the customer's SDK signs each delete with their account key and providers verify the signature locally before unlinking. Provider-side verification code exists; fleet deployment and SDK emission of signed deletes are pending. Until then, deletes are credential-authorized, not signature-gated, and the live terms and agents.md say exactly that.

### Provider-side garbage collection of non-contracted data (shipped)
The economic model pays providers on customer data they can prove they're holding. Non-contracted data earns nothing, so the provider cleans it up locally, without coordinator involvement.

**Shipped:** the provider binary garbage-collects aged non-contracted data, with a recheck pass and a quarantine hold before anything is reclaimed, so a transient bookkeeping error cannot turn into an immediate deletion. Live on the fleet since June 2026. This respects the v3 principle: the provider acts on its own hardware on its own schedule.

### Sovereign recovery (bounded version shipped; durable version in active development)
A customer with their account key, their recovery manifest, and any one live provider holding their data should be able to recover that data without coordinator involvement.

**Shipped today:** a bounded evacuation path. The SDK maintains a local recovery bundle (recovery manifest, cached signed provider directory, pre-fetched download authorizations), and the evacuation tool pulls ciphertext directly from providers using it. This works for the validity window of the most recent pre-fetched authorizations: a bounded bridge, not an indefinite capability. The live customer terms (obsideo.io/terms, section 7) state this limitation in plain language.

**In active development:** durable coordinator-independent recovery, where the customer signs their own download authorizations and providers verify them locally against ownership records written at upload time, with no expiring coordinator-issued material anywhere in the path. The protocol and provider-side implementation exist and have been validated end to end in a coordinator-stopped local network; fleet deployment is the remaining work.

### Provider-signed challenge responses (in flight, design locked 2026-07)
Today, challenge proofs are issued and recorded by the coordinator; customers cannot independently verify them, and the live site says so plainly. The next step gives every provider a signing identity so challenge responses are provider-signed: proof records become attributable artifacts a customer can retain and verify against a published provider public key. Publication of a transparency log is deliberately deferred until the signing foundation is real; the claim this work targets is "provider-signed and independently verifiable," not "trustless."

### Reconciliation (deployed as a continuous loop; classification refinement ongoing)
Closes the gap between what the coordinator thinks providers hold and what they actually hold.

**Deployed:** continuous challenge-driven divergence detection (every believed placement is re-challenged on a continuous cycle, so a record that a provider never actually held fails its next challenge), automatic pruning of phantom placement records, and automatic re-replication back to the replication factor by the rebalancer, which runs continuously and at coordinator start. Placement healing prefers failure-domain diversity when the fleet allows it. This loop has operated in production through real provider failures and a full provider fan-out.

**Ongoing:** a single canonical accounting classifier for every byte bucket (contracted, lapsed, ghost, orphan), so that coordinator bookkeeping divergence is cleanly separated from actual data loss in failure records. Today the failure statistics mix the two, which is why no headline pass-rate figure is published on the live site.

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
