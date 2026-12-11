# MSCXXXX: Synchronized Trust-On-First-Use (TOFU) Cross-Signing

In [Matrix Client-Server API v1.19 (
`#recommended-client-behaviour`)](https://spec.matrix.org/v1.19/client-server-api/#recommended-client-behaviour)
(introduced via [MSC4153](https://github.com/matrix-org/matrix-spec-proposals/pull/4153)), clients are recommended to
flag when another user's cross-signing `master_key` changes and
require acknowledgement before sending encrypted messages. However, v1.19 provides no cross-device synchronization
for pinned identities. This leads to two issues:

- Broken multi-device UX: When Bob resets his cross-signing identity and Alice acknowledges the change on her phone,
  Alice's laptop, desktop, and web sessions still display blocking identity-change errors and require redundant manual
  acknowledgements.
- No protection of new devices: When Alice logs into a new device, that device has an empty local pin database. A
  malicious homeserver can substitute a fake `master_key` for any existing contact during initial sync on the new device
  without triggering any warning.

## Summary

This proposal introduces a synchronized, low-complexity **Trust-On-First-Use (TOFU)** identity-pinning mechanism for
Matrix Cross-Signing based
on [Matrix Client-Server API v1.19](https://spec.matrix.org/v1.19/client-server-api/#cross-signing).

It defines:

1. A cross-signing `tofu_signing_key` for signing and therefore pinning other users' `master_key`s.
2. A boolean property `has_tofu_signing_key` inside the user's `user_signing_key` JSON object, proving to all verified
   devices of the user that a `tofu_signing_key` exists.
3. A rule that enforces warnings whenever TOFU is active for an account and another user's `master_key` carries
   neither a valid `user_signing_key` signature nor a valid `tofu_signing_key` signature, resolved by explicit user
   acceptance (signing with `tofu_signing_key`) or out-of-band verification (signing with `user_signing_key`).
4. A one-time initial TOFU signing step when `tofu_signing_key` is first created, coupled with a strict prohibition
   against automatic background TOFU signing afterwards.

## Proposal

### 1. New signing key

An Ed25519 cross-signing key is introduced with `usage: ["tofu_signing"]`.

Example `tofu_signing_key`:

```json
{
  "user_id": "@alice:example.com",
  "usage": [
    "tofu_signing"
  ],
  "keys": {
    "ed25519:TOFU_SIGNING_PUB_KEY": "TOFU_SIGNING_PUB_KEY"
  },
  "signatures": {
    "@alice:example.com": {
      "ed25519:MASTER_PUB_KEY": "SIGNATURE_BY_MASTER_KEY"
    }
  }
}
```

Similar to `user_signing_key`:

- It MUST be signed by the user's `master_key`.
- It MUST only be visible to the owning user.
- The private Ed25519 seed of `tofu_signing_key` MUST be stored encrypted in global account data
  using [Secret Storage](https://spec.matrix.org/v1.19/client-server-api/#secret-storage) under event type
  `m.cross_signing.tofu_signing`.
- Verified cross-signed devices of the user share the decrypted private key over encrypted to-device messages
  (`m.secret.request` / `m.secret.send`).

### 2. `has_tofu_signing_key` hint property on `user_signing_key`

The `CrossSigningKey` object schema is extended with an optional boolean property:

| Field                  | Type                 | Description                                                                                                                                                                                                   |
|------------------------|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `has_tofu_signing_key` | `boolean` (optional) | Only valid on a `CrossSigningKey` whose `usage` includes `"user_signing"`. When `true`, indicates that the user has established a `tofu_signing_key`. Omitted (or `false`) when no `tofu_signing_key` exists. |

Because `has_tofu_signing_key` is a top-level property of the `user_signing_key` JSON object (outside `signatures` and
`unsigned`), it is covered by the user's `master_key` Ed25519 signature over the canonical JSON of `user_signing_key`.

Example `user_signing_key`:

```json
{
  "user_id": "@alice:example.com",
  "usage": [
    "user_signing"
  ],
  "keys": {
    "ed25519:USER_SIGNING_PUB_KEY": "USER_SIGNING_PUB_KEY"
  },
  "has_tofu_signing_key": true,
  "signatures": {
    "@alice:example.com": {
      "ed25519:MASTER_PUB_KEY": "SIGNATURE_BY_MASTER_KEY"
    }
  }
}
```

### 3. Mandatory Warning Rule

When TOFU is enabled, the client MUST show a clear warning when displaying rooms including `target_user_id` when:

- The `target_user_id` has no `master_key`.
- The `target_user_id`'s `master_key` is not signed by the own `user_signing_key`.
- The `target_user_id`'s `master_key` is not signed by the own `tofu_signing_key`.

Clients SHOULD allow the user to resolve the warning either by out-of-band verification (signing with
`user_signing_key`) or by explicitly accepting the identity (signing `target_user_id`'s current `master_key` with
`tofu_signing_key` and uploading via `/keys/signatures/upload`, which clears the warning across all of the user's
devices).

### 4. Initial TOFU Signing

Whenever a client generates a brand-new `tofu_signing_key` (either during initial cross-signing bootstrap or when
migrating an existing cross-signed account where `has_tofu_signing_key` is not yet `true`):

1. It signs `tofu_signing_key` with `master_key`, stores `m.cross_signing.tofu_signing` in SSSS, and uploads
   `tofu_signing_key` via `/keys/device_signing/upload`.
2. Immediately after uploading `tofu_signing_key`, the client SHOULD initially sign the current `master_key`s of all
   currently known users with `tofu_signing_key` and upload those signatures via `/keys/signatures/upload`. This
   prevents a flood of warnings on first use for pre-existing contacts.
3. Once initial signature uploads succeed, the client signs `user_signing_key` with `"has_tofu_signing_key": true`
   using `master_key` and uploads it via `/keys/device_signing/upload`. Deferring `"has_tofu_signing_key": true` until
   step 3 is recommended so that if the client crashes mid-migration, pre-existing contacts are not prematurely left
   unpinned with warnings across all devices.

Initial TOFU signing MUST NOT run on a device that is receiving or recovering an already-existing `tofu_signing_key`
(via SSSS or `m.secret.send`).

After initial TOFU signing is complete, clients MUST NOT automatically sign any user's `master_key` with
`tofu_signing_key`. Instead, the client MUST let the user approve any new or changed `master_key`.

## Security Considerations

### Malicious Homeserver Threat Model

#### Hide `tofu_signing_key`

Detected immediately: `user_signing_key` (signed by `master_key`) has `has_tofu_signing_key: true`. Client keeps TOFU
active and all unverified contacts show warnings instead of downgrading to non-TOFU mode.

#### Modify `has_tofu_signing_key`

Cryptographically impossible without `master_key` private key: invalidates `master_key` signature on `user_signing_key`.

#### Strip TOFU signature from Bob's `master_key` (DoS)

Causes a visible warning on Bob across devices, never a silent MITM. Because clients never auto-sign
after initial bootstrap, stripping signatures cannot trick any device into silently re-signing Bob's key.

#### Hide rooms or inject fake joins/invites on a new device

Suppose `DEVICE_B` intentionally has not signed Bob (e.g., because Bob's key changed or was never accepted), and Alice
logs into a new `DEVICE_A`. Even if a malicious homeserver omits Bob's existing rooms from `DEVICE_A`'s initial `/sync`,
strips existing signatures, and injects fake `join` or `invite` events for Bob in an incremental `/sync`, `DEVICE_A`
MUST NOT automatically sign Bob's `master_key`. `DEVICE_A` displays a warning and cannot be used as a signing oracle to
silently pin an attacker's key or clear an active warning on `DEVICE_B`.

### Social Graph Privacy

Both `tofu_signing_key` and all signatures produced by `tofu_signing_key` have identical visibility rules to
`user_signing_key`: they are never federated to remote homeservers and are never exposed to other local users in
`/keys/query`. Moreover, `has_tofu_signing_key` resides on `user_signing_key` rather than `master_key`, ensuring that
even a user's participation in TOFU is hidden from other users and remote servers.

### Large Rooms and Bulk-Pinning UI

In large encrypted rooms with frequent membership turnover, displaying a blocking warning for every unpinned newcomer
can create warning fatigue and tempt clients to offer a single-click action to cover all changes.
Clients MUST NOT provide a blind one-click bulk-pinning action: an attacker or malicious homeserver can bundle a
forged or changed `master_key` alongside legitimate newly joined members, causing a single confirmation click to
silently sign and trust the attacker's key across all of the user's devices. Clients SHOULD instead require explicit
per-user confirmation when pinning identities.

## Alternatives

### Storing `has_tofu_signing_key` on `master_key` instead of `user_signing_key`

`master_key` is public and federated to all servers, leaking client capability metadata and requiring `master_key`
rotation (or re-signing `master_key`) when migrating an existing cross-signed account. `user_signing_key` is already
private to the user and signed by `master_key`.

### Storing TOFU pins in encrypted Global Account Data instead of cross-signing signatures

`/keys/signatures/upload` and `/keys/query` already provide conflict-free per-key signature merging, server-managed
incremental sync notifications (`device_lists.changed`), and unified cryptographic signature chain verification
alongside `user_signing_key`.

### Opportunistic auto-signing on incremental `/sync`

Allowing devices to automatically TOFU-sign previously unseen users during incremental `/sync` creates a signing oracle
under an untrusted homeserver: the server can omit a contact from a new device's initial `/sync` (or inject a transient
room invite/join in an incremental `/sync`), trick the new device into auto-signing a forged `master_key`, and use that
valid `tofu_signing_key` signature to clear warnings on all of the user's devices. It also suffers from race conditions
on honest servers when a device catches up after being offline or uses `lazy_load_members`. Requiring explicit user
confirmation after initial bootstrap eliminates these attacks without extra state or device-to-device protocols.

### [MSC3834](https://github.com/matrix-org/matrix-spec-proposals/blob/fayed/tofu/proposals/3834-tofu.md)

The MSC proposed synchronizing TOFU via a fourth cross-signing key (`tofu_signing_key`), but permitted clients to
*silently auto-sign* any unsigned contact whenever no local TOFU signature was present. Because a malicious homeserver
could exploit that rule by stripping `tofu_signing_key` or stripping TOFU signatures from `/keys/query` responses
(tricking a device into treating an existing contact as "first contact" and silently signing an attacker's key), MSC3834
had to introduce significant protocol complexity by introducing a peer-to-peer to-device gossip protocol
(`m.signatures_hash_request` / `m.signatures_hash`) hashing the canonical JSON of the entire cross-signing signature set
across devices.

## Unstable Prefix

While this MSC is experimental, implementations MUST use the following unstable identifiers:

| Stable Identifier                                     | Unstable Identifier                               |
|-------------------------------------------------------|---------------------------------------------------|
| `has_tofu_signing_key` (on `user_signing_key`)        | `de.connect2x.mscXXXX.has_tofu_signing_key`       |
| `tofu_signing` (in `CrossSigningKey.usage`)           | `de.connect2x.mscXXXX.tofu_signing`               |
| `tofu_signing_key` (in `/keys/device_signing/upload`) | `de.connect2x.mscXXXX.tofu_signing_key`           |
| `tofu_signing_keys` (in `/keys/query`)                | `de.connect2x.mscXXXX.tofu_signing_keys`          |
| `m.cross_signing.tofu_signing` (SSSS & `m.secret.*`)  | `de.connect2x.mscXXXX.cross_signing.tofu_signing` |

Homeservers supporting this MSC while experimental MUST advertise `"de.connect2x.mscXXXX": true` in
`unstable_features` on `GET /_matrix/client/versions`.
