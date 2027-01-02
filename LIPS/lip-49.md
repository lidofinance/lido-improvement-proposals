---
lip: 49
title: leanXMSS Keys for Staking Modules
status: WIP
author: Dmitry Gusakov (@dgusakov)
discussions-to: TBD
created: 2026-12-17
---

# LIP-49. leanXMSS Keys for Staking Modules

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [Links](#links) gives their current state and versions.

## Simple Summary

At the migration fork, each validator's leanXMSS public key replaces its BLS public key. From then on, every request that Lido sends for a validator must name the leanXMSS public key. The staking modules store only BLS public keys, and the registrations of [LIP-46][lip-46] leave no record in Lido contracts.

This proposal lets anyone prove the leanXMSS public key of each registered validator after the migration fork. A proof links the BLS public key that a staking module stores to the leanXMSS public key through the validator index. The staking module stores the proven key in place of the BLS public key. A validator without a registration gets a derived key: a leanXMSS public key that the migration fork derives from its BLS public key. Its key needs no proof, and its BLS public key stays in the staking module. From its upgrade on, the staking module returns the derived key of every key whose registered leanXMSS public key is not proven. Lido collects nothing before the migration fork.

**Scope.** This LIP changes these parts of the protocol:

- A new contract, `ForkStateRoots`, shared by all staking modules. Anyone can save two state roots in it once, right after the migration fork: the last one before the fork and the first one after it.
- A new contract, `LeanXMSSKeysVerifier`, one for each staking module. After the migration fork, it proves that a validator index held a key's BLS public key before the fork, and which registered leanXMSS public key the index holds after it. It proves every key against the two saved state roots.
- `BaseModule` ([LIP-33][lip-33]) stores the proven key of each registered validator, and returns only leanXMSS public keys from its upgrade on: the stored key, or the derived key. This LIP defines how it stores and returns every leanXMSS public key, including the new keys of [LIP-50][lip-50].
- The prover tool that already sends CL proofs to the Verifier contracts of the staking modules ([LIP-33][lip-33]) also saves the two state roots and sends these proofs.
- The Lido oracles find Lido validators through a map of validator indices until every registered key is proven.

## Motivation

In the current specification of the migration fork (Izar), a validator's leanXMSS public key replaces its BLS public key ([consensus-specs, Izar, `upgrade_validators_to_izar`][izar-upgrade-validators]):

- A validator whose own registration is finalized in time gets the leanXMSS public key from that registration.
- A validator without a registration gets a key derived from its BLS public key, and exits.

An execution layer request names a validator by a 48-byte field. After the migration fork, the field holds 8 zero bytes followed by the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]). A deposit sent through the current deposit contract is credited to no validator, and the consensus layer refunds it to its withdrawal address ([consensus-specs, Izar, `apply_parent_execution_payload`][izar-parent-payload]).

So after the migration fork, several parts of Lido need each validator's leanXMSS public key:

- Triggerable exits ([LIP-30][lip-30], [LIP-38][lip-38]) send withdrawal requests.
- `ConsolidationGateway` ([LIP-35][lip-35]) sends the EIP-7251 consolidation requests of every Lido flow.
- A top-up deposit names the validator. It goes through the Deposit Security Module ([LIP-44][lip-44]), which [LIP-50][lip-50] replaces with `DepositGateway`.
- The CL proof verifiers prove validator records, which hold the leanXMSS public key, and have to match it to a key of a staking module. They are the Verifier contracts of the staking modules ([LIP-33][lip-33]), and `CLProofVerifier` ([LIP-43][lip-43]), which `ConsolidationGateway` uses.
- The Lido oracles find Lido validators in the beacon state by their public keys.

The registration contract does not tell the sender whether the consensus layer accepted a request, and a later request replaces an earlier one ([LIP-46][lip-46]). So the request that Lido sent is not a reliable source of the key. The beacon state after the migration fork is.

## Specification

### Overview

After the migration fork, a prover proves the leanXMSS public key of every deposited key whose validator registered:

1. In the state of the last block before the migration fork, the validator at index `i` holds the BLS public key that the staking module stores for the key. The first 40 bytes of the two keys are compared, which is enough to identify the key ([Rationale](#rationale)).
2. In the state of the first block after the migration fork, the validator at index `i` holds leanXMSS public key `K`, and its version is `PQ_VALIDATOR_VERSION`. The migration fork gives this version only to a validator with its own registration ([consensus-specs, Izar, `upgrade_validators_to_izar`][izar-upgrade-validators]).

The migration fork keeps every validator at its index, an index never passes to another validator, and a validator's BLS public key never changes before the fork. So the index links the two records, and `K` is the key's leanXMSS public key. The staking module stores `K`, its VRF root and the validator version in place of the BLS public key. The key is then migrated.

After the migration fork, nothing changes a validator's public key. So a key is proven once, and the proof stays valid.

The state roots of these two blocks are saved once, in a contract that all verifiers share. Every proof is made against them, so anyone can prepare the proofs of all keys right after the fork and send them later, when gas is cheap.

From its upgrade on, a staking module returns a leanXMSS public key for every key: the stored key of a migrated or new key, and the derived key of the stored BLS public key otherwise. A key whose BLS public key is still stored belongs to a validator without a registration, which has the derived key and exits at the migration fork, or to a registered validator whose key is not proven yet. [Consumers](#consumers) and [Oracles](#oracles) describe how such keys are used.

This LIP uses these terms:

- **leanXMSS public key.** The 40-byte public key that replaces a validator's BLS public key at the migration fork.
- **Derived key.** The leanXMSS public key that the migration fork derives from the BLS public key of a validator without a registration: the first 40 bytes of the BLS public key ([consensus-specs, Izar, `compute_legacy_xmss_pubkey`][izar-legacy-xmss-pubkey]).
- **Migrated key.** A deposited key whose registered leanXMSS public key is proven and stored in its staking module.
- **New key.** A leanXMSS public key that a node operator uploads after the core upgrade, as [LIP-50][lip-50] describes.
- **Migration fork.** The fork that moves validator signatures from BLS to post-quantum signatures, Izar in the consensus specifications.

### ForkStateRoots

`ForkStateRoots` holds the state roots of the last block before the migration fork and of the first block after it. One contract serves the verifiers of all staking modules. It is not upgradable, and has no roles and no pause. Its only immutable value is `MIGRATION_FORK_SLOT`, the first slot of the migration fork.

Anyone can save the two state roots, in one call for both:

```solidity
/// @notice Saves the state roots of the last block before the migration fork and of the first block
///         after it. Reverts if they are already saved.
/// @param rootsTimestamp timestamp for which the EIP-4788 contract returns the root of `headers[0]`
/// @param headers consecutive beacon block headers, the newest first. The last one is the last block
///        before the migration fork, and the one before it is the first block after the fork.
function saveForkStateRoots(uint64 rootsTimestamp, BeaconBlockHeader[] calldata headers) external;

/// @notice The saved state roots, zero until they are saved.
function preForkStateRoot() external view returns (bytes32);
function postForkStateRoot() external view returns (bytes32);
```

The contract checks that:

- The [EIP-4788][eip-4788] contract returns the root of `headers[0]` for `rootsTimestamp`.
- The parent root in each header is the root of the next header in the list.
- The last header has a slot before `MIGRATION_FORK_SLOT`, and every other header has a slot at or after it. There are at least two headers.

It then saves the state roots of the last two headers and emits `ForkStateRootsSaved` with the slots and the state roots of both blocks. A block has one parent, so only one pair of blocks passes these checks, whoever calls the method. Missed slots around the fork do not matter.

Usually two headers are enough. The EIP-4788 contract returns the root of the parent of the block at the given timestamp, and has no entry for a slot without an execution payload. If the payload of the block that follows the first block after the fork is missing, the caller starts from a later block and adds the headers in between.

The EIP-4788 contract keeps only the last 8191 roots, so the call must come within about a day after the fork.

### LeanXMSSKeysVerifier

Each staking module has its own verifier, as it has its own `Verifier` ([LIP-33][lip-33], [staking-modules, `Verifier`][sm-verifier]). It is not upgradable and keeps its configuration as immutable values: `WITHDRAWAL_ADDRESS` (the address of `WithdrawalVault`), `FORK_STATE_ROOTS` (the address of `ForkStateRoots`), and `MODULE` (the address of its staking module). Its constants are the generalized indices of a validator record in the two states, `GI_*_PRE_IZAR` for the state before the fork and `GI_*` for the state after it.

```solidity
/// @dev As in `Verifier`: a validator record before the migration fork.
struct ValidatorWitness {
    uint64 index;            // index of the validator in the beacon state
    uint32 nodeOperatorId;   // ID of the node operator in the staking module
    uint32 keyIndex;         // index of the key in the key list of the node operator
    Validator object;        // the validator record, with the BLS public key
    bytes32[] proof;
}

/// @dev A validator record after the migration fork.
struct IzarValidatorWitness {
    uint64 index;            // index of the validator in the beacon state
    IzarValidator object;    // the Izar `Validator` record, with the leanXMSS public key
    bytes32[] proof;
}

struct KeyWitness {
    ValidatorWitness preForkValidator;   // the record in the last state before the migration fork
    IzarValidatorWitness validator;      // the record in the first state after it, at the same index
}

/// @notice Proves the registered leanXMSS public keys of deposited keys of `MODULE`
///         and stores them in `MODULE`. Reverts if the fork state roots are not saved.
function processKeysProof(KeyWitness[] calldata keys) external;
```

The verifier reads both state roots from `ForkStateRoots`. It proves `preForkValidator` against the one before the fork, and `validator` against the one after it. A call needs no block header and does not read the EIP-4788 contract. One call proves many keys.

For each key, the verifier first reads the key from `getSigningKeys` by the node operator ID and the key index. If it equals the public key of the record after the fork, the verifier skips it: the key is already migrated, or its validator has no registration and nothing to prove. Otherwise, the verifier checks that:

- The key equals the first 40 bytes of the BLS public key in the record before the fork.
- The validator's withdrawal credentials before the fork hold the address of `WithdrawalVault`.
- Both records are in their states, at the same validator index.
- The execution address of the record after the fork is `WithdrawalVault`.
- The version of the record after the fork is `PQ_VALIDATOR_VERSION`, 3 ([consensus-specs, Izar, "Validator versions"][izar-validator-versions]). A validator without a registration has a lower version.

The verifier then calls `setLeanXMSSKey` on the staking module with the public key, VRF root and version of the record after the fork. A front-run proof of one key of a batch then costs the batch only that key's gas.

`processKeysProof` is permissionless ([Permissionless proofs](#permissionless-proofs)).

### Staking modules

#### Key storage

`BaseModule` ([LIP-33][lip-33]) keeps each key in five storage slots, `B` to `B + 4`. The node operator ID and the key index determine `B`, as now.

| Key | Slots `B` to `B + 2` | Slots `B + 3` and `B + 4` |
|---|---|---|
| Not migrated | The BLS public key and the start of its deposit signature, as now | The rest of the deposit signature |
| Migrated or new | The leanXMSS public key, the VRF root and the validator version | Zero |

A migrated key and a new key have the same layout. Each row of the diagram shows one 32-byte slot, with the most significant byte on the left:

```mermaid
block-beta
    columns 5
    b["Slot B"]       keyHead["leanXMSS public key<br/>First 32 bytes"]:4
    b1["B + 1"]  keyTail["Public key<br/>Last 8 bytes"] vrfHead["VRF root<br/>First 8 bytes"] zero1["Zero<br/>15 bytes"] version["Version<br/>1 byte"]
    b2["B + 2"]  vrfTail["VRF root<br/>Last 32 bytes"]:4
    b3["B + 3"]  zero3["Zero"]:4
    b4["B + 4"]  zero4["Zero"]:4

    classDef slotLabel fill:none,stroke:none
    classDef key fill:#4285df,fill-opacity:0.16,stroke:#4285df
    classDef vrf fill:#23ad8b,fill-opacity:0.16,stroke:#23ad8b
    classDef ver fill:#d99a2b,fill-opacity:0.16,stroke:#d99a2b
    classDef zero fill:#94a3b8,fill-opacity:0.12,stroke:#94a3b8
    class b,b1,b2,b3,b4 slotLabel
    class keyHead,keyTail key
    class vrfHead,vrfTail vrf
    class version ver
    class zero1,zero3,zero4 zero
```

The last byte of slot `B + 1` holds the validator version that the key belongs to, now always `PQ_VALIDATOR_VERSION`, 3 ([consensus-specs, Izar, "Validator versions"][izar-validator-versions]):

- For a migrated key, the verifier passes the version from the proven record to `setLeanXMSSKey`.
- For a new key, the staking module writes `PQ_VALIDATOR_VERSION` at upload. The consensus layer gives this version to every validator created by a deposit ([consensus-specs, Izar, `get_validator_from_deposit`][izar-validator-from-deposit]).
- For a key that is not migrated, the byte is zero, as now. This means only that no version is stored: on the consensus layer, such a validator has a version from 0 to 3.

So a key holds a leanXMSS public key if its stored version is not zero, and a BLS public key otherwise. The staking module keeps no other record of migration.

Slots `B + 3` and `B + 4` of a leanXMSS public key are zero. `setLeanXMSSKey` clears them for a migrated key. The upload of a new key does not write them, and they are already zero: removing a key clears all five of its slots, as now.

The staking module does not store the signature of a new key.

#### Key functions

A staking module tops up only a key that holds a leanXMSS public key: it reverts a top-up for a key whose stored version is zero.

```solidity
/// @notice Writes the proven leanXMSS public key, VRF root and validator version of a deposited key
///         in place of its BLS public key, and zeroes slots `B + 3` and `B + 4`. Reverts if the
///         key is not deposited, if it already has a stored version, or if `version` is zero.
/// @dev Only the holder of `LEANXMSS_VERIFIER_ROLE` can call it.
function setLeanXMSSKey(
    uint256 nodeOperatorId,
    uint256 keyIndex,
    bytes calldata leanXMSSKey,
    bytes calldata vrfRoot,
    uint8 version
) external;

/// @return keys leanXMSS public keys, 40 bytes each, in key order.
///         The stored key for a migrated or new key, the derived key of the stored BLS public key
///         otherwise.
function getSigningKeys(uint256 nodeOperatorId, uint256 startIndex, uint256 keysCount)
    external view returns (bytes memory keys);

/// @return roots VRF roots, 40 bytes each, in key order. The stored root for a migrated or
///         new key, 40 zero bytes otherwise, as the migration fork sets for a validator without a
///         registration.
function getVRFRoots(uint256 nodeOperatorId, uint256 startIndex, uint256 keysCount)
    external view returns (bytes memory roots);
```

`getSigningKeys` keeps its ABI. It changes its format at the upgrade, since the staking module does not know the date of the migration fork. `getVRFRoots` takes the same arguments and returns the roots in the same order. `setLeanXMSSKey` emits `LeanXMSSKeySet` with the node operator ID and the key index.

The stored version decides what the getters return for a key:

![How a key getter chooses what to return](./assets/lip-49/getters_choice.svg)

So what they return changes at the upgrade and, for a registered validator, at the proof of its key. For a key deposited before the migration fork:

![What the key getters return over time](./assets/lip-49/getters_over_time.svg)

The upgrade removes `getSigningKeysWithSignatures`. It serves only deposits. Lido makes none with BLS public keys after the upgrade, and a seed deposit of a new key needs no signature ([LIP-50][lip-50]).

### Consumers

A consumer reads the leanXMSS public keys of validators with `getSigningKeys`, and builds the 48-byte field of an execution layer request from 8 zero bytes and the key. It uses the key as it is, whether the key is migrated or not.

During the migration, the key of a registered validator that is not proven yet is its derived key, which names no validator. So:

- A withdrawal request of triggerable exits, or a consolidation request of `ConsolidationGateway`, for such a validator is a no-op on the consensus layer. Lido loses the request fee, and sends the request again after the proof.
- The staking module refuses a top-up for such a validator ([Staking modules](#staking-modules)). The top-up queue of CSM waits at such a key until its proof.
- A CL proof verifier matches a validator record to the key that the staking module returns. The record of a validator without a registration holds the derived key, so it matches with no proof. The record of a registered validator matches only once its key is migrated.

How each consumer handles these side effects is the subject of future LIPs.

### Oracles

Until every registered key is proven, the Lido oracles find Lido validators through an index map. It maps the first 40 bytes of each Lido validator's BLS public key to its validator index. The map ships with the oracle release for the migration fork. It is built from a state before the fork that holds every Lido validator, such as a state after the last deposit before the fork. Anyone can build the map again from such a state and check the release.

Until the core upgrade, the staking modules return BLS public keys from `getSigningKeys`, and the oracles find every validator through the map by the first 40 bytes of its key.

After the upgrade, for each key, an oracle reads the key from the staking module and finds the validator that holds it in the beacon state. If no validator holds it, the validator registered and its key is not proven yet. The oracle then finds the validator by the index that the map gives for the same key.

Once the beacon state holds the key that the staking modules return for every key deposited before the migration fork, an oracle release drops the map, and the oracles use on-chain data only.

### Prover

Right after the migration fork, the existing prover tool calls `saveForkStateRoots` once. It then builds the proofs from the two states. They do not expire, so it can prepare all of them before the core upgrade.

After the core upgrade, it calls `processKeysProof` for every key deposited before the migration fork that no validator in the beacon state holds, in batches by staking module. Such a key belongs to a registered validator and is not proven yet. It can wait for a low gas price, but until a key is proven, its validator cannot get requests or top-ups ([Consumers](#consumers)).

### Deployment

Once the fork epoch of the migration fork is set, a deployer deploys `ForkStateRoots`, with `MIGRATION_FORK_SLOT` at its first slot. This must happen before the fork, so that the state roots can be saved in time. Saving them needs no role and no vote. If the fork epoch changes after the deployment, the deployer deploys `ForkStateRoots` again. The deployer also deploys a verifier for each staking module, before the core upgrade. The core upgrade, a DAO vote that goes live after the migration fork, upgrades the staking modules, and each staking module grants `LEANXMSS_VERIFIER_ROLE` to its verifier. The vote registers each verifier in `CircuitBreaker` ([LIP-34][lip-34]) with the committee of its staking module, as for the `Verifier` of that staking module ([LIP-33][lip-33]). Proofs start after the upgrade.

The same upgrade must also upgrade the contracts that read keys from the staking modules:

- The exit bus of [LIP-38][lip-38], `TriggerableWithdrawalsGateway` and `WithdrawalVault`.
- `ConsolidationGateway`, `ConsolidationBus` and `ConsolidationMigrator`.
- `Verifier`, `Ejector` and `ValidatorStrikes` of the staking modules.

The details of these upgrades are the subject of other LIPs.

### Unused BLS public keys

An unused key is uploaded to a staking module before the migration fork but not deposited. At the core upgrade, no staking module may hold an unused BLS public key. Lido cannot deposit such a key after the migration fork, and it would block the seed deposits of its staking module until it is removed ([LIP-50][lip-50]).

| Staking module | State in January 2027 | Before the migration fork |
|---|---|---|
| CSM `0x01` | Paused, with no unused keys | Nothing to do while it stays paused |
| CSM `0x02` | Paused, with unused keys | A DAO vote raises the limit of its top-up queue, and Lido then deposits these keys. After that, nothing to do while it stays paused |
| Curated Module v2 | Accepts new keys | Lido contributors ask the node operators not to upload new keys. If that is not enough, its committee pauses it through `CircuitBreaker` ([LIP-34][lip-34]) |

A pause of a staking module stops uploads, while deposits and the removal of unused keys continue. Each pause must last until the core upgrade. A pause through `CircuitBreaker` is temporary, so it must not start too early.

### Roles

| Contract | Role | Holder | Allows |
|---|---|---|---|
| Each staking module | `LEANXMSS_VERIFIER_ROLE` | Its `LeanXMSSKeysVerifier` | Call `setLeanXMSSKey` |
| Each `LeanXMSSKeysVerifier` | `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| Each `LeanXMSSKeysVerifier` | `PAUSE_ROLE` | `CircuitBreaker` and DG Reseal Manager | Call `pauseFor` |
| Each `LeanXMSSKeysVerifier` | `RESUME_ROLE` | DG Reseal Manager | Call `resume` |

### Upgradability

| Contract | Change | Upgrade path |
|---|---|---|
| `ForkStateRoots` | New contract | Not upgradable, no proxy |
| `LeanXMSSKeysVerifier` | New contract | Not upgradable, no proxy |
| Staking modules on `BaseModule` | New functions, event and role. `getSigningKeys` returns leanXMSS public keys. `getSigningKeysWithSignatures` is removed. | Their existing proxies, by a DAO vote |

A later fork needs no new verifier: the two states that the verifier proves against never change, whatever that fork does to the beacon state. If a verifier must be replaced for another reason, the new one reads the same saved state roots from `ForkStateRoots`. The DAO grants `LEANXMSS_VERIFIER_ROLE` to the new verifier and revokes it from the old one. The stored keys stay in the staking modules.

## Rationale

**Why nothing before the migration fork.** A registration can change or be replaced by a fork-consolidation until Ethereum stops processing registrations, shortly before the fork ([EIP-8588][eip-8588]). Earlier proofs would have to follow every change, and later ones would have only a few days. The validator record after the fork is final, so one proof per key is enough.

**Why the proofs use two saved state roots.** Against a root from the EIP-4788 contract, a proof expires in about a day, and a state before the fork takes an extra proof through `historical_summaries`. Against saved roots, a proof never expires, is shorter, and needs no call to the EIP-4788 contract. So all proofs can be prepared at once and sent when gas is cheap. The last state before the fork holds more validators than any earlier one, and the first state after it already holds every registered key.

**Why one call saves both roots.** The parent link between the two blocks proves that no block is between them. So the first caller cannot save another pair of blocks, and the method needs no role.

**Why a shared contract holds the state roots.** All verifiers need the same two roots, so one call within the day after the fork is enough for all of them. The roots also stay available when a verifier is replaced, after the EIP-4788 contract has dropped them. The contract depends on no staking module and no state layout, so it can be deployed before the fork even if the verifiers are not ready.

**Why the validator index.** After the migration fork, the validator record no longer holds the BLS public key. The index is the only link between the record before the fork and the record after it.

**Why the staking modules return derived keys.** `getSigningKeys` returns one 40-byte format for every key, old or new. A derived key is already the right key of a validator without a registration.

**Why only registered keys are proven.** A validator without a registration already has the key that the staking module returns, and exits at the migration fork. Its BLS public key gives its derived key, and its VRF root is zero. A proof would add nothing that the staking module does not already know.

**Why the verifier checks the version.** The version is part of the proven record and shows directly that the validator registered. A key after the fork that differs from the derived key shows the same, but only while the staking modules derive keys exactly as the migration fork does. With the version check, a difference between the two cannot make the verifier store a derived key as a registered one.

**Why the verifier compares 40 bytes.** `getSigningKeys` returns the first 40 bytes of a stored BLS public key, so the staking module needs no separate getter for BLS public keys. Nobody can feasibly find a second valid BLS public key with the same first 40 bytes and sign a deposit for it. The migration fork relies on the same 40 bytes to tell validators without a registration apart.

**Why the staking modules store the validator version.** The version shows directly what kind of key the slots hold. It shares slot `B + 1` with the key and the VRF root, so it takes no extra storage write, and a getter needs no extra storage read to check it. A BLS public key fills only the first 16 bytes of slot `B + 1`, and the staking modules have always written the rest as zero. So every BLS public key already in storage reads as version zero, and the upgrade changes no stored key.

A future fork may add a validator version with another kind of key. The stored version then tells the kinds apart, with no new proof for the keys already stored. It describes the stored key, not the current state of the validator: if a later fork changes the version of existing validators, the stored one does not follow.

**Why `setLeanXMSSKey` clears `B + 3` and `B + 4`.** A leanXMSS public key does not use these slots. Clearing them removes the old deposit signature and refunds gas.

**Why consumers use derived keys during the migration.** A wrong EL-initiated request is ignored and costs only its fee, so the consumers need no on-chain check of migration. Top-ups are the exception: the staking module refuses one for a key that is not migrated. The deposit contract of [LIP-50][lip-50] also rejects a key that names no validator, so no ETH is lost. But the check in the staking module does not depend on that contract, and it also stops top-ups of validators without a registration, which exit at the migration fork.

**Why the oracles keep a map.** Proofs take time after the fork, while the oracles report from the first frame after it. The map lets them find every Lido validator from the start, without waiting for proofs. The map ships with the oracle release, so no oracle member needs a state from before the fork after it.

## Security Considerations

### Threat model

The stored keys are correct only if these assumptions hold:

- The EIP-4788 contract returns correct beacon block roots.
- The generalized indices match the containers of the proven states.
- Only a contract that checks proofs as this LIP describes holds `LEANXMSS_VERIFIER_ROLE`.
- `MIGRATION_FORK_SLOT` is the first slot of the migration fork.
- No fork moves a validator to another index, and only the migration fork changes a validator's public key.
- The migration fork gives `PQ_VALIDATOR_VERSION` only to validators with their own registration.
- The migration fork gives a validator without a registration the first 40 bytes of its BLS public key as its key, and a zero VRF root, as the staking modules return them.
- A deposited key never moves to another key index in its staking module, and a staking module ID always points to the same module address.
- No two deposited keys have the same BLS public key, and no two validators have BLS public keys with the same first 40 bytes.
- Every validator of a deposited key is in the state of the last block before the migration fork. Lido stops new validator deposits early enough for this.

### Permissionless proofs

A caller can only store a key that the beacon state holds, and a stored key never changes. So a proof cannot harm the protocol, and a missing proof only delays the consumers.

## Failure Modes

**Nobody saves the state roots in time.** About a day after the migration fork, the EIP-4788 contract no longer returns the roots that `saveForkStateRoots` needs. The verifiers then cannot prove any key. This shows before the core upgrade, so the vote can use verifiers with another roots contract, which reaches the same two blocks through `historical_summaries`. Migration is delayed, and nothing is lost.

**The prover is late after the migration fork.** Registered validators whose keys are not migrated wait longer for their requests and top-ups ([Consumers](#consumers)). Anyone can send the missing proofs.

**A deposit goes through the old deposit contract after the migration fork.** The consensus layer refunds it to the withdrawal address, `WithdrawalVault` for Lido, whatever key the deposit names ([consensus-specs, Izar, `apply_parent_execution_payload`][izar-parent-payload]). This works only while the execution layer turns the deposits of the old contract into requests. Once it stops, the ETH stays locked in the old contract. The core upgrade moves every deposit path of Lido to the deposit contract of [LIP-50][lip-50].

**The oracle release ships a wrong index map.** All oracle members use the same map, so they reach consensus on reports that miss or misplace the validators of unproven registered keys. The map can be checked against any state before the migration fork, and proofs make it unneeded key by key.

**A verifier has a wrong generalized index.** Proofs revert, or a wrong proof passes. The committee of its staking module can pause the verifier through `CircuitBreaker`, and the DAO replaces it. The saved state roots do not depend on the indices, so the new verifier uses them too.

## Known Issues

- **Dependencies on LIP-50.** New keys and deposits after the migration fork are the subject of [LIP-50][lip-50]. This LIP needs three things from it:
  - an upload stores a new key in the layout of [Key storage](#key-storage);
  - Lido deposits and tops up only through its deposit contract ([Failure Modes](#failure-modes));
  - an upload reverts if its leanXMSS public key is already used in any staking module. No Lido contract maps a leanXMSS public key back to a Lido key, so this LIP adds no duplicate check of its own. The deposit contract, [EIP-8394][eip-8394], rejects a key that is already deposited, or preregistered with other data.
- **The format of `getSigningKeys` changes at the upgrade.** Off-chain tools that read keys must handle 40-byte keys from then on. No getter returns the full BLS public key after the upgrade. It remains in the `SigningKeyAdded` events of the staking modules. Between the migration fork and the upgrade, the staking modules still return BLS public keys, which name no validator. In this window, Lido cannot exit or consolidate validators ([LIP-46][lip-46]).
- **Staking modules without `BaseModule`.** The verifier reads keys only through `BaseModule`. Validators of other staking modules are expected to exit or be consolidated before the migration fork.
- **Key rotation.** A proven key stays valid only while a validator cannot change its key. If a later fork adds key rotation, the staking modules need a way to update a proven key.
- **stVaults are out of scope.** A `StakingVault` is the withdrawal address of its validators ([LIP-47][lip-47]).

## Links

**Normative.** An implementation of this LIP needs these documents.

- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `96c24f0b`)
- [consensus-specs, `specs/izar`][cs-izar] (migration fork, unstable specification without a fork epoch, at `96c24f0b`)
- [EIP-4788: Beacon block root in the EVM][eip-4788]
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]

**Informative.**

- [EIP-8394: Post-Quantum Deposit System Contract][eip-8394] (draft, at `834d4536`)
- [EIP-8588: Disable Post-Quantum Material Registration][eip-8588] (draft, at `61e1cfdc`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [LIP-34: CircuitBreaker — Programmable panic layer][lip-34]
- [LIP-35: Staking Router v3][lip-35]
- [LIP-38: Withdrawals Oracle and Active Rebalancing][lip-38]
- [LIP-43: Ensuring Compatibility with Ethereum’s Glamsterdam Upgrade][lip-43]
- [LIP-44: Optimistic Top-Ups for 0x02 Validators][lip-44]
- [LIP-46: PQ Material Registration for Staking Modules][lip-46]
- [LIP-47: PQ Material Registration for stVaults][lip-47]
- [LIP-50: Post-Quantum Deposits for Lido Core][lip-50]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-4788]: https://eips.ethereum.org/EIPS/eip-4788
[eip-8394]: https://github.com/ethereum/EIPs/blob/834d4536261eb6841218316a77bae1df6e192173/EIPS/eip-8394.md
[eip-8588]: https://github.com/ethereum/EIPs/blob/61e1cfdca08dbe8e153f0faa9e1955c13dd15be9/EIPS/eip-8588.md
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/heze
[cs-izar]: https://github.com/ethereum/consensus-specs/tree/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar
[izar-upgrade-validators]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/fork.md#new-upgrade_validators_to_izar
[izar-validator-from-deposit]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/beacon-chain.md#modified-get_validator_from_deposit
[izar-validator-versions]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/beacon-chain.md#validator-versions
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-legacy-xmss-pubkey]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/beacon-chain.md#new-compute_legacy_xmss_pubkey
[izar-parent-payload]: https://github.com/ethereum/consensus-specs/blob/96c24f0bf94be8d38c7e116b8fa94e05d41c4e95/specs/izar/beacon-chain.md#modified-apply_parent_execution_payload
[sm-verifier]: https://github.com/lidofinance/staking-modules/blob/dabbc41173d724c892df5c944161bbaf3d4c349c/src/Verifier.sol

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-34]: ./lip-34.md
[lip-35]: ./lip-35.md
[lip-38]: ./lip-38.md
[lip-43]: ./lip-43.md
[lip-44]: ./lip-44.md
[lip-46]: ./lip-46.md
[lip-47]: ./lip-47.md
[lip-50]: ./lip-50.md
