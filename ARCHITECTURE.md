# Obsideo Drive — Architecture

This document describes how Obsideo Drive works: the components, the protocol they speak, and the design principles that constrain what each one is allowed to do. It is the single canonical reference for the system's design. If something here disagrees with another doc in this repo or elsewhere, this doc is right and the other one needs updating.

**Status:** v2 (end-to-end encryption) is current. v3 (no unilateral coordinator authority over user data) is partially shipped; the coordinator's administrative delete path was removed in production on 2026-07-23, and the remaining v3 work is tracked in [ROADMAP.md](ROADMAP.md). Last updated: 2026-07-24.

---

## 1. What it is

Obsideo Drive is a decentralized object-storage network. Customers upload encrypted data; independent operators run storage providers that hold the ciphertext; a coordinator allocates placements and verifies that providers are still holding what they say they're holding. Providers are paid per verified storage interval, in USDC, based on how much paid customer data they prove they're holding.

The thing that makes it not just another S3-API-compatible storage system is who holds what:

- **Customers hold their own encryption keys.** The coordinator cannot read customer data — not won't, *cannot*. The encryption happens client-side; the keys never leave the customer's device.
- **Providers hold ciphertext on hardware they own.** They can choose to delete it at any time. The protocol doesn't (and architecturally can't) prevent that. What it does instead is make it economically irrational to delete paid customer data: providers earn only on data they can prove they're holding.
- **The coordinator is a placement and verification service**, not a data path. Customer data flows directly between customer and provider; the coordinator is never on the bytes path.

Those three properties — customer-held keys, provider hardware sovereignty, coordinator-as-placement-not-pipe — are the design's foundation. Everything else follows from them.

---

## 2. Design principles

Two principles are load-bearing. Code that violates either gets reverted.

### Principle 1 (v2) — End-to-end encryption is a definitional property

The coordinator must be architecturally incapable of reading customer plaintext. Not "won't" or "shouldn't" — *cannot*. No operator-access path to coordinator infrastructure may lead to decryption. Encryption happens in the customer's SDK using customer-held keys; the coordinator stores metadata and references but never material that could decrypt content.

This rules out designs that put the coordinator in the key-handling path: KMS-style wrap/unwrap, escrow, recovery via coord-issued tokens. All explicitly rejected. The customer is the keyholder; the network is the durable bytestore.

### Principle 2 (v3) — No unilateral coordinator authority over user data

A coordinator-issued instruction to delete or modify customer data is not legitimate without a customer signature on it. The customer is the only party that can authorize destructive operations on their data.

There's an important nuance here that gets misread: **this is not a claim that providers cannot delete user data.** Of course they can — providers run code on hardware they own. The protocol defines what is *authorized*, not what is *possible*. Retention of paid customer data is enforced by economics (a provider that deletes paid data stops earning on it), not by preventing the capability. This is the right way around: protocols that try to deny providers control over their own machines tend to require either trusted hardware or fictional authority, both of which are bigger problems than the one they were trying to solve.

A consequence of v3 is **sovereign recovery**: a customer with their own keys, their recovery manifest, and any one live provider holding their data can recover that data without coordinator involvement. The coordinator is not an availability bottleneck.

---

## 3. The three components

### Coordinator

**What it does.** Allocates placements (decides which providers hold each new upload), runs the verification challenger on a continuous cycle (a full pass targets roughly every 4 hours), settles per-cycle storage payments, accepts customer-authorized delete requests, tracks accounts and quotas, exposes admin and operator endpoints for fleet management.

**What it does not do.** Hold customer keys. See plaintext. Run code on provider machines. Authorize deletes on its own. Sit in the data path between customer and provider.

**What's published.** The coordinator code is currently private. This will change as the codebase stabilizes; the protocol it speaks is documented here regardless.

### Storage provider

**What it does.** Holds ciphertext objects on operator-owned hardware. Serves uploads and downloads against coordinator-issued tokens. Responds to challenges with merkle proofs of held data. Reports liveness via heartbeat. Replicates from peers when coordinator-signed replication tokens are presented.

**What it does not do.** Decide what to store (placement is the coordinator's role). Decrypt anything. Trust unsigned requests. Charge customers (settlement is between coordinator and provider).

**Code:** [github.com/Regan-Milne/obsideo-provider](https://github.com/Regan-Milne/obsideo-provider) — public, Go, single statically-linked binary.

### SDK

**What it does.** Generates encryption keys client-side. Encrypts data before upload. Computes merkle roots used for content addressing and challenge proofs. Produces recovery manifests. Handles upload, download, and (in v3) signs delete requests.

**What it does not do.** Send keys anywhere. Trust the coordinator with anything beyond placement and verification metadata.

**Code:** Being open-sourced. The current package is `@obsideo/sdk`.

---

## 4. Encryption model

Two supported modes, chosen at account creation and immutable for the account's lifetime:

- **Managed mode** (the default, described below): the SDK encrypts client-side using customer-held keys. The ends of the E2E path are the SDK on each side.
- **External mode** (shipped 2026-05): the customer hands the SDK bytes already encrypted by their own E2EE layer; the SDK chunks, content-addresses, and replicates without encrypting or decrypting. Client-side encryption in this mode is enforced by a working agreement, not by code: the customer accepts an attestation at onboarding, and the same language is anchored in the customer terms of service (obsideo.io/terms, section 4).

Both modes preserve the load-bearing property: the coordinator cannot decrypt customer data, because keys never enter Obsideo's systems in either mode.

In managed mode, a customer holds two keys: an account key (long-lived, identifies them to the network for billing) and a per-object data key (random, unique per upload).

```
Upload:
  1. SDK generates random 32-byte data key K.
  2. SDK encrypts plaintext with AES-256-GCM(K) → nonce ‖ ciphertext ‖ tag.
  3. SDK computes the merkle root of the ciphertext (used as the object's
     network-wide identifier).
  4. SDK requests an upload token from the coordinator (account-authenticated).
  5. SDK uploads ciphertext directly to the provider(s) the coordinator
     designated.
  6. SDK records the data key in the customer's local recovery manifest.
     The coordinator never sees K.

Download:
  1. SDK requests a download token from the coordinator.
  2. SDK fetches ciphertext from any holding provider.
  3. SDK looks up K in the local recovery manifest.
  4. SDK decrypts locally.
```

The merkle root serves a dual purpose: it identifies the object across the network (no separate object IDs), and it's the commitment the provider proves against during challenges. A provider that doesn't hold the actual ciphertext can't produce a valid merkle proof for a random chunk index, so challenges are unforgeable in practice.

Recovery manifests are how customers preserve the ability to decrypt across device replacements. The manifest is small (it's just a list of object IDs and their data keys); customers back it up the same way they'd back up any small but critical file. Loss of the manifest is loss of the ability to decrypt — but the ciphertext on the network remains intact, so a future-recovered manifest can still be used.

---

## 5. Storage protocol

When a customer uploads an object:

1. The coordinator selects a set of eligible providers — currently any provider that is `active` status and has heartbeated within the last few minutes.
2. The coordinator issues an upload token authorizing those providers to receive bytes for this specific merkle root from this specific account.
3. The customer's SDK uploads ciphertext directly to each designated provider. The coordinator is not on this path.
4. Providers acknowledge receipt; the coordinator marks the object as held by those providers.
5. The default replication factor is 3. Customers can set lower (down to 1) at upload time by specifying `replication_factor`; the coordinator caps the upper bound.

Provider selection prefers failure-domain diversity when the fleet allows it: a soft cap of one replica per declared failure domain, with graceful fallback when there are fewer domains than replicas (shipped 2026-07). Operator and facility independence of replicas is therefore preferred, not guaranteed; the live site says so explicitly. Beyond domain awareness, selection does not weight by score or latency; the system assumes operator economic incentives plus the challenge protocol filter out bad providers without a placement-time scoring layer.

When a provider goes offline (no heartbeat for the stale threshold) or fails challenges repeatedly, the drift is detected by the continuous challenge cycle, phantom placement records are pruned, and the coordinator's rebalancer re-replicates affected objects to healthy providers automatically (deployed; runs continuously and at coordinator start, with cross-domain preference). See the reconciliation entry in [ROADMAP.md](ROADMAP.md) for what remains.

---

## 6. Challenge protocol

The coordinator runs the challenger as a continuous streaming cycle (a full pass over the network targets roughly every 4 hours): for each (provider, object) pair the coordinator believes is held, it issues a challenge.

```
Challenge:
  1. Coordinator picks a random chunk index for this object.
  2. Coordinator sends challenge token to provider:
     POST /challenge { merkle_root, chunk_index, nonce, exp }
  3. Provider returns the merkle proof for that chunk.
  4. Coordinator verifies the proof against the stored merkle root.
  5. Pass / fail recorded. Pass during the cycle = paid for the cycle.
     Fail = no payment for that placement that cycle.
```

Why random chunks: a provider that wants to fake holding the data has to either hold it (the honest case), or compute an arbitrary chunk's contents from nothing (impossible against a cryptographic hash). The challenge surface area is the whole object; you can't game it by retaining a single chunk.

A failed challenge does not by itself trigger eviction. A pattern of failures over time signals that a provider has lost data, and the coordinator routes new placements elsewhere; reconciliation may pull the affected objects to other providers. The score variable from earlier system designs has been removed in favor of the simpler "challenge pass history *is* the signal" model.

---

## 7. Payment model

Two revenue streams. Both go to providers; the coordinator earns nothing per-byte.

**Storage credit (per passing challenge).** Every challenger cycle, for each (provider, object) where the challenge passed and the object's account is paid-tier and active:

```
credit = object_size × provider_rate × cycle_duration
```

The provider rate is contractual per operator: founding providers are grandfathered at $3/TB/month; the target band for new providers is lower.

A failed challenge that cycle yields zero credit. Partial credit doesn't exist; the protocol doesn't try to estimate "how much of the object was held." Either the proof verifies or it doesn't.

**Customer egress.** Per byte served on a customer download (rate TBD; egress payment is on the design map). Replication pulls between providers don't count — those are network-maintenance traffic, not compensated.

Settlement is per challenger cycle, denominated in USDC on Noble. Providers configure a Noble withdrawal address and call the operator API to request payouts.

A few intentional non-features: there is no separate score variable that decays and recovers; there is no 24-hour billing tick (settlement is challenger-coupled); there is no `storage_time` mode that accrues regardless of verification. The model is "prove it, get paid; don't, don't."

---

## 8. Threat model

What each party can and cannot do, given the design as built:

### Coordinator operator
- ✅ Can: see object metadata (sizes, merkle roots, providers, accounts, payment ledger). Issue tokens authorizing operations. Run the challenger. Settle payments. Reject placements (an account can be denied service).
- ❌ Cannot: decrypt customer data (no keys). Modify ciphertext (held by providers). Delete customer objects through any administrative path (the coordinator's admin delete route was removed in production 2026-07-23; deletes require the customer's account credentials, and signature-gated deletes remain the v3 target, see Roadmap). Be on the byte path between customer and provider (architectural).

### Storage provider operator
- ✅ Can: read ciphertext bytes. Delete or corrupt local data on their own hardware (and lose payments on it). Refuse to serve. Run the binary anywhere. Prune non-contracted data via the binary's built-in garbage collection (recheck plus quarantine hold before reclaim).
- ❌ Cannot: decrypt without the customer's data key. See file names, paths, or metadata beyond what the merkle root and tokens reveal. Forge a challenge proof for data they don't hold (cryptographically prevented). Receive payment for objects they can't prove they're holding.

### Customer
- ✅ Can: upload, download, and (in v3) sign deletes. Choose replication factor. Recover from any single live provider holding their data, without coordinator involvement.
- ❌ Cannot: recover data without their account key + recovery manifest (loss of either is loss of access). Force a provider to serve faster than it does. Skip payment (account billing is enforced).

### What everyone has to trust
- The cryptography (AES-256-GCM, Ed25519, the merkle construction). Standard primitives, used standardly.
- The customer's own device, briefly, during encryption and decryption. There is no path that avoids this; if your local machine is compromised, you have a problem the protocol cannot solve.
- The customer's care of their account key and recovery manifest. The protocol does not rescue you from losing both.

---

## 9. Non-goals

A few things people sometimes assume Obsideo Drive does, that it deliberately doesn't:

- **It doesn't try to prevent providers from deleting your data.** No protocol can — providers run code on their own machines. The protocol makes deletion unprofitable for paid data, which is the actual property you want.
- **It doesn't keep your keys for you.** If you lose your recovery manifest, that's it. We don't have a backdoor.
- **It doesn't offer a public bucket / non-encrypted upload mode.** The encryption is mandatory; that's what makes it E2E.
- **It doesn't dictate provider hardware.** A laptop on a hotel WiFi can be a provider; a 4U server in a colo can be a provider. The challenge protocol filters for "you can prove you're still holding it" without caring how.

---

## See also

- [README.md](README.md) — project entry point and component overview
- [ROADMAP.md](ROADMAP.md) — what's shipped, what's next
- [github.com/Regan-Milne/obsideo-provider](https://github.com/Regan-Milne/obsideo-provider) — provider source
