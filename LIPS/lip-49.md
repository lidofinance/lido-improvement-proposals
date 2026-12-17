---
lip: 49
title: leanXMSS Key Registry
status: WIP
author: Dmitry Gusakov (@dgusakov)
discussions-to: TBD
created: 2026-12-17
---

# LIP-49. leanXMSS Key Registry

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [Links](#links) gives their current state and versions.

## Simple Summary

At the migration fork, each validator's leanXMSS public key replaces its BLS public key. From then on, every request that Lido sends for a validator must name the leanXMSS public key. Lido stores only BLS public keys, and the registrations of [LIP-46][lip-46] leave no record in Lido contracts.

This proposal adds `CommonKeysRegistry`, which stores the leanXMSS public key that each Lido validator registered, and the way back from a key to the Lido key that uses it, for the duplicate check. Anyone fills it with proofs against the beacon state. It stores no legacy keys: a consumer computes them.

**Scope.** This LIP changes these parts of the protocol:

- A new contract, `CommonKeysRegistry`, stores the leanXMSS public keys.
- A new contract, `PreForkKeysVerifier`, proves registrations and exits before the migration fork, and writes the keys to the registry.
- A new contract, `PostForkKeysVerifier`, proves validator records after the migration fork, and writes the keys to the registry.
- The prover tool that already sends CL proofs to the Verifier contracts of the staking modules ([LIP-33][lip-33]) also sends the proofs for the registry.

## Motivation

In the current specification of the migration fork (Izar), a validator's leanXMSS public key replaces its BLS public key ([consensus-specs, Izar, `compute_validators`][izar-compute-validators]):

- A validator with a registration gets the first 40 bytes of its PQ material as its public key.
- A validator without a registration gets a key derived from its BLS public key, and exits.

An execution layer request names a validator by a 48-byte field. After the migration fork, the field holds 8 zero bytes followed by the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]).

So after the migration fork, several parts of Lido need each validator's leanXMSS public key:

- Triggerable exits ([LIP-30][lip-30]) send withdrawal requests.
- `ConsolidationGateway` ([LIP-35][lip-35]) sends the EIP-7251 consolidation requests of every Lido flow, and proves the record of the target validator, which holds the leanXMSS public key.
- A top-up deposit names the validator, whether it goes through `TopUpGateway` ([LIP-35][lip-35]) or through the Deposit Security Module ([LIP-44][lip-44]).
- The CL proof verifiers prove validator records, which hold the leanXMSS public key, and have to match it to a key of a staking module. They are the Verifier contracts of the staking modules ([LIP-33][lip-33]), and `CLProofVerifier`, `CLValidatorVerifier` and `ValidatorExitDelayVerifier` ([LIP-43][lip-43]).
- A staking module that takes new keys has to reject a key that a Lido validator already uses. A deposit with such a key tops up the existing validator and credits its stake to the wrong node operator.

The registration contract does not tell the sender whether the consensus layer accepted a request, and a later request replaces an earlier one ([LIP-46][lip-46]). So the request that Lido sent is not a reliable source of the key. The beacon state is.

## Specification

### Overview

The registry fills in two steps (Figure 1):

1. **Before the migration fork.** Once the consensus layer holds PQ registrations, the prover proves the registration of each registered Lido validator against the beacon state, and proves it again when it changes. The registry stores its leanXMSS public key. If the validator then initiates an exit or becomes the source of an EIP-7251 consolidation, the prover proves it, and the registry removes the key. The freeze of [LIP-46][lip-46] stops the changes before the fork and leaves the prover time to finish.
2. **After the migration fork.** For a Lido validator whose registered key the registry does not hold, the prover proves its validator record before the fork and after it, and the registry stores the key. For a validator that has its legacy key, the proof removes any key stored before the fork.

![The proof and read flows. The prover, the existing tool, calls processRegistrationProof and processExitProof on PreForkKeysVerifier before the migration fork, and processValidatorProof on PostForkKeysVerifier after it. Both verifiers read beacon block roots from the EIP-4788 contract and BLS public keys from the staking modules, and call setKey and removeKey on CommonKeysRegistry. Consumers read the registry with getKey, getKeys, getModuleKey, getModuleKeys, getKeyRef and isKeyUsed.](./assets/lip-49/proof_flows.png)

*Figure 1. Proof and read flows.*

This LIP uses these terms:

- **Key reference.** `keccak256(abi.encode(moduleId, nodeOperatorId, keyIndex))`, where `moduleId` is the staking module's ID in `StakingRouter` and `keyIndex` is the index of the key in the node operator's key list.
- **leanXMSS public key.** The 40-byte public key that replaces a validator's BLS public key at the migration fork.
- **Legacy key.** The leanXMSS public key that the migration fork derives from the BLS public key of a validator without a registration ([consensus-specs, Izar, `compute_legacy_xmss_pubkey`][izar-legacy-xmss-pubkey]).
- **Freeze.** The pause of the PQ registration gateway and adapters before the migration fork ([LIP-46][lip-46]).
- **Migration fork.** The fork that moves validator signatures from BLS to post-quantum signatures, Izar in the consensus specifications.

### CommonKeysRegistry

The registry keeps two maps:

| Map | Value | Used by |
|---|---|---|
| Key reference → leanXMSS public key | 40 bytes | Triggerable exits, `ConsolidationGateway`, top-ups |
| `keccak256(leanXMSS public key)` → key reference | The key reference that uses the key | The CL proof verifiers, the duplicate check |

A leanXMSS public key belongs to at most one key reference. A key reference has at most one leanXMSS public key.

The registry also caches a map from a staking module's address to its ID in `StakingRouter`. A staking module does not know its ID, so it reads its own keys with `getModuleKey` and `getModuleKeys`, which take the ID from the map by `msg.sender`, and revert for any other caller. Anyone can call `syncModules` to cache a staking module that `StakingRouter` added later.

The registry checks no proofs. It takes keys from a contract that holds `VERIFIER_ROLE`, as a staking module takes reports from its `Verifier` ([LIP-33][lip-33]).

```solidity
struct KeyRef {
    uint256 moduleId;        // ID of the staking module in StakingRouter
    uint256 nodeOperatorId;  // ID of the node operator in the staking module
    uint256 keyIndex;        // index of the key in the key list of the node operator
}

/// @notice Sets the leanXMSS public key of a key, replacing its previous key and that key's reverse entry.
///         Reverts if another key reference uses the new key.
function setKey(KeyRef calldata ref, bytes calldata leanXMSSKey) external;

/// @notice Removes the leanXMSS public key of a key and its reverse entry. Reverts if the key has none.
function removeKey(KeyRef calldata ref) external;

/// @return leanXMSS public key of the key, or empty bytes if none is proven
function getKey(KeyRef calldata ref) external view returns (bytes memory);

/// @return keys leanXMSS public keys of `keysCount` keys of the node operator from `startIndex`,
///         40 bytes each, in key order. A key with no leanXMSS public key gets 40 zero bytes.
function getKeys(uint256 moduleId, uint256 nodeOperatorId, uint256 startIndex, uint256 keysCount)
    external view returns (bytes memory keys);

/// @notice Caches the addresses of the staking modules that StakingRouter holds and the registry does not.
///         Permissionless: StakingRouter never changes the address of a module.
function syncModules() external;

/// @return leanXMSS public key of a key of the calling staking module, or empty bytes if none is proven.
///         Reverts if the caller is not a cached staking module.
function getModuleKey(uint256 nodeOperatorId, uint256 keyIndex) external view returns (bytes memory);

/// @return keys As `getKeys`, for the calling staking module. Reverts if the caller is not a cached staking module.
function getModuleKeys(uint256 nodeOperatorId, uint256 startIndex, uint256 keysCount)
    external view returns (bytes memory keys);

/// @return Key reference that uses the leanXMSS public key, or zero if none
function getKeyRef(bytes calldata leanXMSSKey) external view returns (bytes32);

/// @return True if a Lido key uses the leanXMSS public key
function isKeyUsed(bytes calldata leanXMSSKey) external view returns (bool);
```

### Verifiers

Two verifiers write to the registry, each through `VERIFIER_ROLE`. Both follow `Verifier` of the staking modules ([LIP-33][lip-33], [staking-modules, `Verifier`][sm-verifier]). Each is not upgradable, keeps its configuration as immutable values and generalized indices as constants, and checks one proof per call.

A proof starts from a `RecentHeaderWitness`: a beacon block header and the timestamp for which the [EIP-4788][eip-4788] contract returns its root. The verifier checks that root against the header, and then proves data against the header's state root. The post-fork verifier proves a block before the migration fork with a `HistoricalHeaderWitness`, through `historical_summaries` of the recent state. A proof also holds the staking module ID, which with the node operator ID and the key index of the `ValidatorWitness` gives the key reference.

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
```

For each key, both verifiers check that:

- The validator record before the migration fork holds the key that the staking module returns from `getSigningKeys` for the node operator ID and the key index. The verifier finds the staking module by its ID through `StakingRouter`.
- The validator pays to `WithdrawalVault`: its withdrawal credentials hold the address of `WithdrawalVault` before the migration fork, and its execution address is `WithdrawalVault` after it.

All proof functions are permissionless. A proof only copies data from the beacon state, so a caller cannot write anything that the beacon state does not hold.

#### PreForkKeysVerifier

The pre-fork verifier proves states of the fork before the migration fork. Its immutable values are `WITHDRAWAL_ADDRESS`, `FIRST_SUPPORTED_SLOT` (the first slot of the fork that adds PQ registrations), `MIGRATION_FORK_SLOT`, `MIGRATION_FORK_TIMESTAMP`, and the addresses of the registry and `StakingRouter`.

```solidity
struct RegistrationWitness {
    uint64 offset;                    // in validator_pq_registrations
    ValidatorPQRegistration object;
    bytes32[] proof;
}

struct ProcessRegistrationInput {
    RecentHeaderWitness recentBlock;
    uint256 moduleId;
    ValidatorWitness validator;
    RegistrationWitness registration;
}

struct ProcessExitInput {
    RecentHeaderWitness recentBlock;
    uint256 moduleId;
    ValidatorWitness validator;
}

/// @notice Proves the registration of a Lido key and sets its leanXMSS public key in the registry.
function processRegistrationProof(ProcessRegistrationInput calldata data) external;

/// @notice Proves that the validator of a Lido key initiated an exit and removes its leanXMSS public key from the registry.
function processExitProof(ProcessExitInput calldata data) external;
```

Both functions revert for a recent block before `FIRST_SUPPORTED_SLOT` or at or after `MIGRATION_FORK_SLOT`, and once `block.timestamp` reaches `MIGRATION_FORK_TIMESTAMP`, so that a proof from before the fork cannot undo a proof after it.

`processRegistrationProof` also checks that:

- The registration belongs to the validator.
- The registration was written after the one that the verifier last proved for the key reference.

The same proof covers both kinds of entry. If the entry registers the validator for itself, its `target_index` is the validator's own index, and the verifier sets the first 40 bytes of its PQ material as the key's leanXMSS public key in the registry. If a fork-consolidation overwrote the entry, its `target_index` is another validator and its PQ material is empty ([consensus-specs, Heze, `process_validator_pq_registration_request`][heze-registration-request]), and the verifier removes the key's leanXMSS public key from the registry, if it holds one. Either way, the verifier records the slot of the entry for the key reference.

A validator without a registration, and the source of a fork-consolidation, have no key to prove: both exit at the migration fork, the source of an applied fork-consolidation at once, with its balance moved to the target ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]).

`processExitProof` also checks that the validator's exit epoch is set. Initiating an exit sets it, and so does becoming the source of an EIP-7251 consolidation. Both remove the registration.

The verifier then removes the key's leanXMSS public key from the registry, if it holds one, and records the key reference as exited. `processRegistrationProof` reverts for an exited key reference. Without that record, a registration proof from a state before the exit could set the key again.

#### PostForkKeysVerifier

The post-fork verifier proves a recent state after the migration fork and a state before it. Its immutable values are `WITHDRAWAL_ADDRESS`, `FIRST_SUPPORTED_SLOT`, `MIGRATION_FORK_SLOT`, `CAPELLA_SLOT`, and the addresses of the registry and `StakingRouter`. It holds the generalized indices of both layouts, `GI_*_PRE_IZAR` and `GI_*`, and picks them by `MIGRATION_FORK_SLOT`, as `Verifier` does by `GLOAS_SLOT`.

```solidity
struct ProcessValidatorInput {
    RecentHeaderWitness recentBlock;         // after the migration fork
    HistoricalHeaderWitness preForkBlock;    // before the migration fork
    uint256 moduleId;
    ValidatorWitness preForkValidator;       // the record in the state of preForkBlock
    IzarValidatorWitness validator;          // the record in the recent state, at the same index
}

/// @notice Proves the validator records of a Lido key before and after the migration fork,
///         with preForkBlock proven through historical_summaries of the recent state.
function processValidatorProof(ProcessValidatorInput calldata data) external;
```

The recent block is at or after `MIGRATION_FORK_SLOT`. The block before the fork is at or after `FIRST_SUPPORTED_SLOT` and before `MIGRATION_FORK_SLOT`. `processValidatorProof` also checks that the record after the fork is the validator at the same index. The migration fork keeps every validator at its index, so the index links the two records.

The verifier computes the legacy key from the BLS public key of the record before the fork ([consensus-specs, Izar, `compute_legacy_xmss_pubkey`][izar-legacy-xmss-pubkey]). If the record after the fork holds it, the verifier removes the key's leanXMSS public key from the registry. Otherwise, it sets the record's public key as the key's leanXMSS public key in the registry.

### Prover

The existing prover tool gets one new proof type for each proof function of the verifiers.

1. Once the consensus layer holds PQ registrations, the registry and the pre-fork verifier are deployed ([Deployment](#deployment)).
2. Until the freeze, the prover calls `processRegistrationProof` for every key whose validator has a registration, and again whenever that registration changes. After the freeze, it proves the registrations it has not proven yet.
3. Until the migration fork, the prover calls `processExitProof` for every key in the registry whose validator has initiated an exit or become the source of an EIP-7251 consolidation.
4. After the migration fork, the prover calls `processValidatorProof` for every key whose record holds a registered key that the registry does not hold, and for every key that the registry holds while its record holds the legacy key.

### Consumers

After the migration fork, a consumer gets a validator's leanXMSS public key with `getKey`, or the keys of a node operator with `getKeys`. If the registry holds no key, the validator has its legacy key, which the consumer computes from the BLS public key that the staking module stores. The consumer builds the 48-byte field of an execution layer request from 8 zero bytes and the key. A CL proof verifier gets the key reference of a proven validator record with `getKeyRef`. A staking module reads its own keys with `getModuleKey` and `getModuleKeys`.

How triggerable exits, `ConsolidationGateway`, top-ups and the CL proof verifiers use the registry is the subject of future LIPs.

### Deployment

This LIP needs no DAO vote to start. The registry and the pre-fork verifier are not attached to any existing Lido contract: they only read from `StakingRouter`, the staking modules and the EIP-4788 contract, which anyone can do, and no existing contract reads from them until future LIPs.

Once the consensus layer holds PQ registrations, a deployer deploys:

1. The registry, behind an `OssifiableProxy` whose admin is the Aragon Agent.
2. The pre-fork verifier, with `FIRST_SUPPORTED_SLOT` at the first slot of the fork that adds PQ registrations.

The registry is initialized with `VERIFIER_ROLE` for the pre-fork verifier, and every contract with the roles of [Roles](#roles). The deployer then calls `syncModules`. Once the migration fork is specified, the post-fork verifier is deployed, and a DAO vote grants it `VERIFIER_ROLE`. Any later change, such as a new verifier, also takes a DAO vote.

### Roles

| Contract | Role | Holder | Allows |
|---|---|---|---|
| Registry | `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| Registry | `VERIFIER_ROLE` | `PreForkKeysVerifier`, `PostForkKeysVerifier` | Call `setKey` and `removeKey` |
| Each verifier | `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| Each verifier | `PAUSE_ROLE` | The pauser committee of [LIP-46][lip-46] | Call `pauseFor` |
| Each verifier | `RESUME_ROLE` | Aragon Agent | Call `resume` |

### Upgradability

| Contract | Change | Upgrade path |
|---|---|---|
| `CommonKeysRegistry` | New contract | `OssifiableProxy`, controlled by the DAO |
| `PreForkKeysVerifier` | New contract | Not upgradable, no proxy |
| `PostForkKeysVerifier` | New contract | Not upgradable, no proxy |

The pre-fork verifier stops at the migration fork on its own, so its role needs no revocation. A fork that changes the beacon state containers takes a new verifier, which serves both layouts around that fork's slot, as the staking modules did for Gloas. The DAO grants `VERIFIER_ROLE` to the new verifier and revokes it from the old one. The stored keys stay in the registry.

## Rationale

**Why the freeze.** Proofs start as soon as registrations appear and follow their changes. The freeze stops the changes before the fork, so the last proofs stand, and leaves the prover time to finish. After the freeze, a registration changes only by removal, which an exit proof covers. So the registry holds the keys at the migration fork, and triggerable exits do not wait for proofs.

**Why a second proof after the fork.** The proof before the fork cannot see a later exit or EIP-7251 consolidation, and the prover may miss a registration before the fork. The validator record after the fork is final.

**Why no legacy keys.** A legacy key follows from the BLS public key, which the staking module already stores. So a consumer computes it when needed, and the registry holds only the keys that node operators chose.

**Why the registry stores no validator index.** After the migration fork, the validator record no longer holds the BLS public key. A proof of a record from before the fork links the key reference to the validator index whenever it is needed, so the registry does not store the index.

**Why two verifiers.** The proofs before and after the migration fork read containers of different forks and check different data, and each verifier is retired on its own schedule.

**Why the registry caches module addresses.** A staking module does not know its ID, which `StakingRouter` assigns. `StakingRouter` never changes a module's address and never reuses an ID, so a cached entry never goes stale, and a module can read its keys by `msg.sender` without an ID.

**Why the key reference, and not the BLS public key.** A key reference needs no BLS public key, so the registry treats the keys of validators deposited after the migration fork the same way. Consumers already address keys by staking module, node operator and index.

**Why the reverse map lists the used keys.** The consensus layer already keeps leanXMSS public keys unique. What Lido needs is the way back from a key to the key reference, for the CL proof verifiers. The same map answers whether a Lido validator uses a key.

**Why every key is proven, and not on demand.** The duplicate check needs every key before staking modules take new keys. By the migration fork, Lido has few validators, so proving all of them costs little.

## Security Considerations

### Threat model

The registry is correct only if these assumptions hold:

- The EIP-4788 contract returns correct beacon block roots.
- The generalized indices match the containers of the proven state.
- Only a contract that checks proofs as this LIP describes holds `VERIFIER_ROLE`.
- `historical_summaries` of a state after the migration fork commits to the states before it.
- The EVM computes the legacy key as the consensus layer derives it.
- A deposited key never moves to another index, a staking module ID always points to the same module address, and staking module IDs and node operator IDs are never reused. Otherwise a key reference would point to another key.
- No two deposited keys have the same BLS public key.

### Permissionless proofs

A caller can only store a key early, from a state before a later change. A registration proof never replaces a newer registration with an older one, an exit is final, and the proof after the fork removes a key that changed later.

## Failure Modes

**The prover misses an exit before the migration fork, or is late after it.** Until the proof after the fork arrives, the registry may hold a stale key for an exiting validator, or no key for a registered one. For the second, a consumer computes the legacy key, and a request with it is ignored until the proof arrives.

**A wrong generalized index after an upgrade of the consensus layer.** Proofs revert, or a wrong proof passes. The pauser committee can pause the affected verifier, and the DAO replaces it.

## Known Issues

- **New keys after the migration fork.** How a staking module writes a new key to the registry, at upload or at deposit, is the subject of future LIPs. After the fork, a deposit must name a leanXMSS public key: one that names a BLS public key is ignored, and its amount is not credited ([consensus-specs, Izar, `process_deposit_request`][izar-deposit-request]).
- **Computing legacy keys.** The post-fork verifier and the consumers compute legacy keys. The migration fork derives them with SHAKE256 ([consensus-specs, Izar, `compute_legacy_xmss_pubkey`][izar-legacy-xmss-pubkey]), which the EVM has no opcode for. Core developers plan either a SHAKE256 precompile or a derivation with keccak256 instead, and this LIP needs one of them. How the staking modules use legacy keys, including in the duplicate check, is the subject of future LIPs.
- **Staking modules without `BaseModule`.** The verifiers read keys only through `BaseModule`. Validators of other staking modules are expected to exit or be consolidated before the migration fork.
- **stVaults are out of scope.** A `StakingVault` is the withdrawal address of its validators ([LIP-47][lip-47]).

## Links

**Normative.** An implementation of this LIP needs these documents.

- [LIP-46: PQ Material Registration for Staking Modules][lip-46]
- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `b157da78`)
- [consensus-specs, `specs/izar`][cs-izar] (migration fork, unstable specification without a fork epoch, at `b157da78`)
- [EIP-4788: Beacon block root in the EVM][eip-4788]
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]

**Informative.**

- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [LIP-35: Staking Router v3][lip-35]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]
- [LIP-43: Ensuring Compatibility with Ethereum’s Glamsterdam Upgrade][lip-43]
- [LIP-44: Optimistic Top-Ups for 0x02 Validators][lip-44]
- [LIP-47: PQ Material Registration for stVaults][lip-47]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-4788]: https://eips.ethereum.org/EIPS/eip-4788
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/heze
[cs-izar]: https://github.com/ethereum/consensus-specs/tree/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar
[heze-registration-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/heze/beacon-chain.md#new-process_validator_pq_registration_request
[izar-compute-validators]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-compute_validators
[izar-consolidation-targets]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-get_consolidation_targets
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-legacy-xmss-pubkey]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#new-compute_legacy_xmss_pubkey
[izar-deposit-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#modified-process_deposit_request
[sm-verifier]: https://github.com/lidofinance/staking-modules/blob/dabbc41173d724c892df5c944161bbaf3d4c349c/src/Verifier.sol

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-35]: ./lip-35.md
[lip-42]: ./lip-42.md
[lip-43]: ./lip-43.md
[lip-44]: ./lip-44.md
[lip-46]: ./lip-46.md
[lip-47]: ./lip-47.md
