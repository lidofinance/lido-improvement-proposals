---
lip: 47
title: PQ Material Registration for stVaults
status: WIP
author: Vladimir Gorkavenko (@vgorkavenko)
discussions-to: TBD
created: 2026-12-07
---

# LIP-47. PQ Material Registration for stVaults

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [LIP-46][lip-46-links] gives their current state and versions.

## Simple Summary

[LIP-46][lip-46] lets node operators of the Lido staking modules register post-quantum (PQ) material for their validators. This proposal does the same for stVaults. For such a validator, the withdrawal address is the `StakingVault` contract, so that contract sends the registration.

**Scope.** This LIP changes these parts of the protocol:

- `StakingVault` gets a function that sends registration requests.
- The stVaults interface and the stVaults command-line tool get a registration flow.
- The registration monitoring of LIP-46 also tracks the validators of the stVaults connected to `VaultHub`.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

The consensus layer accepts a registration only from the validator's withdrawal address ([LIP-46, Motivation][lip-46-motivation]). For a validator of an stVault, that address is the `StakingVault` contract, and it cannot send an EIP-8483 request today. So no validator of an stVault can register PQ material, whatever its node operator does. A validator without a registration exits at the migration fork.

## Specification

This LIP uses the terms of [LIP-46][lip-46-overview].

### StakingVault

This LIP adds one function to `StakingVault`.

```solidity
/// @notice Sends PQ registration requests for validators of the vault
///         to the registration contract.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, one for each BLS public key
/// @param signatures Proofs of possession, one for each BLS public key
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function registerPQMaterial(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    bytes[] calldata signatures,
    address refundRecipient
) external payable;
```

Only the vault's node operator can call the function. The call reverts if `msg.value` is zero or an array is empty. The function reads the fee for one request and reverts if `msg.value` does not cover that fee for all requests. It sends the requests through the request library of LIP-46 ([LIP-46, "Request library"][lip-46-request-library]) and returns the rest of `msg.value` to the refund recipient.

For each request, the `StakingVault` contract emits `PQRegistrationRequestAdded` ([LIP-46, "Events"][lip-46-events]). The event is in the contract's ABI.

The function differs from the staking modules' path of LIP-46 in two ways:

- `StakingVault` has no getter for the fee. The caller reads the fee from the registration contract.
- `StakingVault` keeps no list of its validators, so it does not check the BLS public keys. If a request names a validator with a different withdrawal address, the consensus layer ignores it and the fee is lost.

### Off-chain components

Registration monitoring ([LIP-46, "Registration monitoring"][lip-46-registration-monitoring]) also covers the validators of the stVaults connected to `VaultHub`.

The stVaults interface and the stVaults command-line tool each get a registration flow. They follow the same rules as the staking modules' interface ([LIP-46, "Operator interfaces"][lip-46-operator-interfaces]).

The notes for node operators in LIP-46 apply to a vault's node operator as well ([LIP-46, "Node operators"][lip-46-node-operators]).

### Upgradability

The DAO controls the upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| `StakingVault` | New implementation with `registerPQMaterial` | `PinnedBeaconProxy` behind one beacon. One beacon upgrade changes all `StakingVault` contracts that are not ossified |

The upgrade does not change the storage layout of `StakingVault`.

**Change of the request library.** The request library is internal code of `StakingVault`, as it is of `WithdrawalVault`. Any change to it, such as a new size of the proof of possession, takes new implementations of both contracts.

## Rationale

**Why the node operator of an stVault registers.** The node operator holds the validator keys, and letting the vault owner register would take changes in `VaultHub` and a new `Dashboard`.

## Security Considerations

The first two assumptions of the [LIP-46 threat model][lip-46-threat-model] apply here.

### A stolen node operator address

A thief who holds a vault's node operator address can register their own PQ material for the vault's validators. After the migration fork, the thief signs for those validators and can get them slashed, but cannot withdraw the stake.

A vault's node operator address cannot be changed. If it is stolen, the vault owner can exit the validators before the migration fork.

### ETH flows

The function spends only `msg.value`: the fee goes to the registration contract, and the rest goes to the refund recipient. The refund is a call to the refund recipient, and it is the last thing the function does.

## Failure Modes

Two failure modes of LIP-46 apply to stVaults: the consensus layer ignores a request, and the fee rises inside a batch ([LIP-46, Failure Modes][lip-46-failure-modes]). A pause of the PQ registration gateway does not affect stVaults.

## Known Issues

- **Ossified vaults.** An ossified `StakingVault` contract keeps the implementation it had when it was ossified. If that implementation has no `registerPQMaterial`, the node operator cannot register, the vault's validators exit at the migration fork, and their balance returns to the vault. An ossified `StakingVault` contract cannot be connected to `VaultHub`.
- **Known issues of LIP-46.** Three of them apply to stVaults as well: validators with `0x01` withdrawal credentials, no notice to the node operator, and a late request ([LIP-46, Known Issues][lip-46-known-issues]).

## Links

**Normative.** An implementation of this LIP needs this document and the documents it lists as normative.

- [LIP-46: PQ Material Registration for Lido Staking Modules][lip-46]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

[lip-46]: ./lip-46.md
[lip-46-links]: ./lip-46.md#links
[lip-46-motivation]: ./lip-46.md#motivation
[lip-46-overview]: ./lip-46.md#overview
[lip-46-request-library]: ./lip-46.md#request-library
[lip-46-events]: ./lip-46.md#events
[lip-46-registration-monitoring]: ./lip-46.md#registration-monitoring
[lip-46-operator-interfaces]: ./lip-46.md#operator-interfaces
[lip-46-node-operators]: ./lip-46.md#node-operators
[lip-46-threat-model]: ./lip-46.md#threat-model
[lip-46-failure-modes]: ./lip-46.md#failure-modes
[lip-46-known-issues]: ./lip-46.md#known-issues
