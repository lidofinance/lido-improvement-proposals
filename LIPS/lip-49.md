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

This proposal adds `CommonKeysRegistry`, a contract that stores the leanXMSS public key of every Lido validator. Anyone fills it with proofs against the beacon state: before the migration fork from the registrations, and after it from the validator records. The registry also lists every leanXMSS public key that Lido validators use, so that staking modules can reject a duplicate key later.

**Scope.** This LIP changes these parts of the protocol:

- A new contract, `CommonKeysRegistry`, stores the leanXMSS public keys and checks the proofs.
- The prover tool that already sends CL proofs to the Verifier contracts of the staking modules ([LIP-33][lip-33]) also sends the proofs for the registry.

## Motivation

In the current specification of the migration fork (Izar), a validator's leanXMSS public key replaces its BLS public key ([consensus-specs, Izar, `compute_validators`][izar-compute-validators]):

- A validator with a registration gets the first 40 bytes of its PQ material as its public key.
- A validator without a registration gets a key derived from its BLS public key, and exits.

An execution layer request names a validator by a 48-byte field. After the migration fork, the field holds 8 zero bytes followed by the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]).

So after the migration fork, several parts of Lido need each validator's leanXMSS public key:

- Triggerable exits ([LIP-30][lip-30]) send withdrawal requests.
- `ConsolidationGateway` ([LIP-35][lip-35]) sends the EIP-7251 consolidation requests of every flow that goes through `ConsolidationBus`, such as those of [LIP-35][lip-35] and [LIP-42][lip-42]. It also proves the record of the target validator, which holds the leanXMSS public key.
- A top-up deposit names the validator, whether it goes through `TopUpGateway` ([LIP-35][lip-35]) or through the Deposit Security Module ([LIP-44][lip-44]).
- The CL proof verifiers prove validator records, which hold the leanXMSS public key, and have to match it to a key of a staking module. They are the Verifier contracts of the staking modules ([LIP-33][lip-33]), and `CLProofVerifier`, `CLValidatorVerifier` and `ValidatorExitDelayVerifier` ([LIP-43][lip-43]).
- A staking module that takes new keys has to reject a key that a Lido validator already uses. A deposit with such a key tops up the existing validator and credits its stake to the wrong node operator.

The registration contract does not tell the sender whether the consensus layer accepted a request, and a later request replaces an earlier one ([LIP-46][lip-46]). So the request that Lido sent is not a reliable source of the key. The beacon state is.

## Specification

### Overview

The registry fills in two steps (Figure 1):

1. **Before the migration fork.** [LIP-46][lip-46] freezes the registrations of Lido validators. After the freeze, the prover proves each Lido validator against the beacon state: its index, and its registration if it has one. The registry stores the index and the leanXMSS public key.
2. **After the migration fork.** The prover proves the validator record of each Lido validator whose key changed at the fork, or that had no registration. The registry stores the key from the record.

Consumers read the key by a key reference, and find the key reference by the leanXMSS public key.

*Figure 1. To be added.*

This LIP uses these terms:

- **Key reference.** `keccak256(abi.encode(moduleId, nodeOperatorId, keyIndex))`, where `moduleId` is the staking module's ID in `StakingRouter` and `keyIndex` is the index of the key in the node operator's key list.
- **leanXMSS public key.** The 40-byte public key that replaces a validator's BLS public key at the migration fork.
- **Legacy key.** The leanXMSS public key that the migration fork derives from the BLS public key of a validator without a registration ([consensus-specs, Izar, `compute_legacy_xmss_pubkey`][izar-legacy-xmss-pubkey]).
- **Freeze.** The pause of the PQ registration gateway and adapters before the migration fork ([LIP-46][lip-46]).
- **Proof start slot.** The first slot whose state the registry accepts for a proof before the migration fork. A DAO vote sets it after the freeze.
- **Migration fork.** The fork that moves validator signatures from BLS to post-quantum signatures, Izar in the consensus specifications.

### CommonKeysRegistry

The registry keeps three maps:

| Map | Value | Used by |
|---|---|---|
| Key reference → validator index | The index of the key's validator | The proof after the migration fork |
| Key reference → leanXMSS public key | 40 bytes | Triggerable exits, `ConsolidationGateway`, top-ups |
| `keccak256(leanXMSS public key)` → key reference | The key reference that uses the key | The CL proof verifiers, the duplicate check |

A leanXMSS public key belongs to at most one key reference. A key reference has at most one leanXMSS public key.

```solidity
struct KeyRef {
    uint256 moduleId;        // ID of the staking module in StakingRouter
    uint256 nodeOperatorId;  // ID of the node operator in the staking module
    uint256 keyIndex;        // index of the key in the key list of the node operator
}

/// @notice Proves the validators of Lido keys, and their registrations,
///         in a state at or after the proof start slot.
function proveRegistrations(RegistrationProof[] calldata proofs) external;

/// @notice Proves the validator records of Lido keys in a state after the migration fork.
function proveValidators(ValidatorProof[] calldata proofs) external;

/// @return leanXMSS public key of the key, or empty bytes if none is proven
function getKey(KeyRef calldata ref) external view returns (bytes memory);

/// @return proven True if the key's validator index is proven
/// @return validatorIndex Index of the key's validator
function getValidatorIndex(KeyRef calldata ref) external view returns (bool proven, uint64 validatorIndex);

/// @return Key reference that uses the leanXMSS public key, or zero if none
function getKeyRef(bytes calldata leanXMSSKey) external view returns (bytes32);

/// @return True if a Lido key uses the leanXMSS public key
function isKeyUsed(bytes calldata leanXMSSKey) external view returns (bool);

/// @notice Sets the proof start slot. Callable once.
function setProofStartSlot(uint64 slot) external;
```

Both proof functions are permissionless. A proof only copies data from the beacon state, so a caller cannot write anything that the beacon state does not hold.

#### Proofs

Each proof starts from a beacon block root that the [EIP-4788][eip-4788] contract returns, as the CL proof verifiers of [LIP-33][lip-33] do. A recent state is always enough: before the migration fork it holds the current registrations, and after it the current validator records. The registry checks Merkle proofs by generalized indices, which depend on the fork of the proven state.

For each key, both proofs check the following:

- The key reference names a deposited key: `keyIndex` is lower than the node operator's number of deposited keys.
- The validator pays to `WithdrawalVault`: its withdrawal credentials hold the address of `WithdrawalVault` before the migration fork, and its execution address is `WithdrawalVault` after it.

#### Before the migration fork

A `RegistrationProof` holds a key reference, a validator index, the validator record, and optionally the validator's entry in `validator_pq_registrations`, each with its Merkle proof. `proveRegistrations` checks that:

- The proof start slot is set, and the proven state is at or after it and before the migration fork.
- The validator record holds the BLS public key that the staking module stores for the key reference. The registry finds the staking module through `StakingRouter` and reads the key through the `BaseModule` interface ([LIP-33][lip-33]).

The registry then stores the validator index. If the proof holds a registration, the registry also checks that:

- The registration belongs to the validator, and it registers the validator for itself, not a fork-consolidation.
- The registration was written at or before the proof start slot.

It then stores the first 40 bytes of the PQ material as the leanXMSS public key. The call reverts if another key reference already uses that leanXMSS public key.

A validator without a registration, and the source of a fork-consolidation, get only an index. At the migration fork both exit: the source of an applied fork-consolidation at once, with its balance moved to the target ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]). A second proof for the same key reference stores the same data again, or reverts if it differs.

#### After the migration fork

A `ValidatorProof` holds a key reference and the validator record, with its Merkle proof, in a state after the migration fork. `proveValidators` checks that:

- The key reference has a proven validator index.
- The proven record is the validator at that index.

The registry then stores the record's public key as the leanXMSS public key, and replaces the key that it stored before the fork, if any. It moves the reverse entry to the new key. The call reverts if another key reference already uses the new key.

The validator index links the record to the key, because the migration fork keeps every validator at its index. So the proof after the fork does not need the BLS public key.

This proof covers every case where the key at the fork differs from the one proven before it:

- A validator without a registration gets its legacy key.
- A validator that initiated an exit after the proof loses its registration, and gets its legacy key.
- A registration that the migration fork ignores leaves the validator with its legacy key.

### Prover

The prover is the existing tool that sends CL proofs to the Verifier contracts of the staking modules ([LIP-33][lip-33]). It gets two new proof types, one for each proof function of the registry. It needs no role, since both proof functions are permissionless.

1. After the freeze, and after the consensus layer has processed and finalized the last Lido request, a DAO vote sets the proof start slot.
2. The prover then sends a `RegistrationProof` for every deposited key of the staking modules that has not exited.
3. After the migration fork, the prover sends a `ValidatorProof` for every key whose record holds a key other than the one in the registry.

### Consumers

After the migration fork, a consumer gets a validator's leanXMSS public key with `getKey`, and builds the 48-byte field of an execution layer request from 8 zero bytes and the key. A CL proof verifier gets the key reference of a proven validator record with `getKeyRef`.

How triggerable exits, `ConsolidationGateway`, top-ups and the CL proof verifiers use the registry is the subject of future LIPs.

### Roles

| Role | Holder | Allows |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| `SET_PROOF_START_SLOT_ROLE` | Aragon Agent | Call `setProofStartSlot` |
| `PAUSE_ROLE` | The pauser committee of [LIP-46][lip-46] | Pause both proof functions |
| `RESUME_ROLE` | Aragon Agent | Resume both proof functions |

### Upgradability

| Contract | Change | Upgrade path |
|---|---|---|
| `CommonKeysRegistry` | New contract | `OssifiableProxy`, controlled by the DAO |

The registry is upgradable because its Merkle proofs depend on the containers of the beacon state, and the migration fork is not specified yet.

## Rationale

**Why proofs, and no record at registration.** A request that Lido sends may be ignored, replaced or dropped at the migration fork. Only the beacon state shows which key the validator ends up with.

**Why after the freeze.** After the freeze, no Lido registration can change, except by removal when its validator initiates an exit. So one proof per key is enough before the fork, and the registry holds the keys at the migration fork, without a period in which triggerable exits wait for proofs.

**Why a second proof after the fork.** The proof before the fork cannot see a later exit, and cannot tell a registration that the fork ignores. The validator record after the fork is final. The registry cannot compute the legacy key itself, because the migration fork derives it with SHAKE256, which the EVM does not offer.

**Why the key reference, and not the BLS public key.** A key reference needs no BLS public key, so the registry treats the keys of validators deposited after the migration fork the same way. Consumers already address keys by staking module, node operator and index.

**Why the reverse map lists the used keys.** The consensus layer already keeps leanXMSS public keys unique. What Lido needs is the way back from a key to the key reference, for the CL proof verifiers. The same map answers whether a Lido validator uses a key.

**Why every key is proven, and not on demand.** The duplicate check needs every key before staking modules take new keys. By the migration fork, Lido has few validators, so proving all of them costs little.

## Security Considerations

### Threat model

The registry is correct only if these assumptions hold:

- The EIP-4788 contract returns correct beacon block roots.
- The generalized indices match the containers of the proven state.
- A deposited key never moves to another index, and staking module IDs and node operator IDs are never reused. Otherwise a key reference would point to another key.
- No two deposited keys have the same BLS public key.

### Permissionless proofs

A proof copies data from the beacon state, so a caller cannot store a wrong key. A caller can only store a key early, from a state before a later change. The proof start slot prevents a proof from a state before the freeze. The proof after the fork replaces a key that changed later.

### Legacy keys

A node operator can register the legacy key of another validator. The migration fork ignores such a registration ([consensus-specs, Izar, `get_validator_pq_registrations`][izar-registrations]), but the proof before the fork stores it. The proof after the fork replaces it with the validator's legacy key.

## Failure Modes

**The prover is late after the migration fork.** Until the proof arrives, the registry holds the key from before the fork. For a validator that exited before the fork, a request with that key is ignored. Such a validator is already exiting.

**A wrong proof start slot.** A slot before the last Lido request is finalized lets a proof store a key that changes later. The proof after the fork corrects it.

**A wrong generalized index after an upgrade of the consensus layer.** Proofs revert, or a wrong proof passes. The pauser committee can pause both proof functions.

## Known Issues

- **New keys after the migration fork.** How a staking module writes a new key to the registry, at upload or at deposit, is the subject of future LIPs. After the fork, a deposit must name a leanXMSS public key: one that names a BLS public key is ignored, and its amount is not credited ([consensus-specs, Izar, `process_deposit_request`][izar-deposit-request]).
- **Staking modules without `BaseModule`.** The registry reads keys only through `BaseModule`. Validators of other staking modules are expected to exit or be consolidated before the migration fork.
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
[izar-compute-validators]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-compute_validators
[izar-registrations]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-get_validator_pq_registrations
[izar-consolidation-targets]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-get_consolidation_targets
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-legacy-xmss-pubkey]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#new-compute_legacy_xmss_pubkey
[izar-deposit-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#modified-process_deposit_request

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-35]: ./lip-35.md
[lip-42]: ./lip-42.md
[lip-43]: ./lip-43.md
[lip-44]: ./lip-44.md
[lip-46]: ./lip-46.md
[lip-47]: ./lip-47.md
