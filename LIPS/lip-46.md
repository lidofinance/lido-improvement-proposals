---
lip: 46
title: PQ Material Registration for Lido Validators
status: WIP
author: Vladimir Gorkavenko (@vgorkavenko)
discussions-to: TBD
created: 2026-12-04
---

# LIP-46. PQ Material Registration for Lido Validators

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [Links](#links) gives their current state and versions, and [Open Questions](#open-questions) lists what is still undecided.

## Simple Summary

Ethereum plans to move validator signatures from BLS to post-quantum signatures. Before the move, [EIP-8483][eip-8483] lets a validator's withdrawal address register post-quantum (PQ) material for that validator. For a validator that runs through Lido, the withdrawal address is a Lido contract. The node operator holds the validator keys but cannot send the registration.

This proposal lets node operators register PQ material for the Lido validators they run. Only validators with compounding (`0x02`) withdrawal credentials can register.

**Scope.** This LIP changes these parts of the protocol:

- The staking modules with `0x02` withdrawal credentials get a registration function, storage for the registered PQ material and a delay for replacing it.
- A new PQ registration gateway passes these staking modules' requests to `WithdrawalVault`.
- `WithdrawalVault` and `StakingVault` get a function that sends registration requests.
- `LidoLocator` gets the address of the gateway.
- The operator interfaces get a registration flow.
- Lido gets registration monitoring, which tracks the registrations of Lido validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request that lets a validator's withdrawal address (the execution address in its withdrawal credentials) commit 64 bytes of PQ material for that validator. The first 32 bytes are a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). EIP-8483 gives the other 32 bytes no meaning, but says they are intended for verifiable random function (VRF) data. The consensus layer keeps one entry of PQ material per validator, and a later request overwrites it. How the PQ material is used is left to a later fork, which EIP-8483 calls the migration fork ([EIP-8483, Abstract][eip-8483-abstract] and ["Replacing instead of dropping existing registrations"][eip-8483-replacing]).

The consensus layer authorizes a registration by where it comes from: it accepts a request only if the source address is the validator's withdrawal address ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). There are four more conditions: the consensus layer knows the validator, the validator has compounding (`0x02`) withdrawal credentials, it has not initiated an exit, and no current registration holds the same leanXMSS public key ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]).

For a validator of a Lido staking module, the withdrawal address is `WithdrawalVault`. For a validator of an stVault, it is the `StakingVault` contract. Neither contract can send an EIP-8483 request today, so no Lido validator can register PQ material, whatever its node operator does.

The node operator chooses the PQ material: it generates the leanXMSS key, keeps the secret part, and signs with that key after the migration fork. Lido contracts hold no validator keys. So the protocol needs a path where the node operator supplies the PQ material and the withdrawal address sends the request.

A validator without a registration cannot stay active after the migration fork. It gets a derived key that nobody can sign with, exits at the migration fork and becomes withdrawable at most 2^14 epochs later ([consensus-specs `pq` branch, `fork.md`, Introduction][pq-fork-introduction] and [`UNREGISTERED_VALIDATOR_WITHDRAWABILITY_DELAY`][pq-withdrawability-delay]).

## Specification

### Overview

Registration has two paths, one for each kind of withdrawal address (Figure 1).

![Two registration paths. In a staking module, the owner address calls the staking module, which calls the PQ registration gateway, then WithdrawalVault, then the registration contract. In an stVault, the node operator calls StakingVault, which calls the registration contract. Later, the consensus layer accepts or ignores each request.](./assets/lip-46/registration_paths.png)

*Figure 1. Registration paths.*

Blue: new contract. Grey: Ethereum. Each path is one transaction. Dotted arrow: later, outside that transaction.

This LIP uses these terms:

- **Owner address.** The address that `getNodeOperatorOwner` returns for a node operator. It is the manager address if the node operator has extended manager permissions, and the reward address otherwise.
- **Registration contract.** The EIP-8483 predeploy that receives validators' requests.
- **Proof of possession.** A leanXMSS signature over the chain, the BLS public key and the leanXMSS public key. The registration contract verifies it.
- **Deployment.** The moment the registration contract appears at its address. From then on it verifies and queues requests. Before that, a registration call reverts.
- **Activation.** The moment the fork that includes EIP-8483 goes live. From then on the consensus layer processes the queued requests, and the fee depends on demand.
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on the consensus layer uses the registered PQ material and no longer processes registration requests.

On both paths, the caller sends the PQ material and a proof of possession for each key, together with ETH for the registration contract's fee.

A successful transaction does not mean that the consensus layer holds the registration. The consensus layer starts to process queued requests only at activation. It checks each request when it processes it, ignores a request that fails a check, and does not refund the fee ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]).

![Timeline with three moments: deployment, activation and the migration fork. Before activation, requests wait in the registration contract's queue, the fee is fixed, and registration monitoring forecasts. After activation, the consensus layer processes the requests, the fee depends on demand, and registration monitoring reads the beacon state and forecasts.](./assets/lip-46/activation_timeline.png)

*Figure 2. Before and after EIP-8483 activates.*

The Lido contracts in this LIP work the same way in both periods of Figure 2. When EIP-8483 activates, only the fee changes and the consensus layer starts to process the requests.

Before activation, the registration contract charges a fixed fee. After activation, the fee rises when a block holds more requests than a target number, even within that block, and falls when later blocks hold fewer ([sys-asm#60, `main.eas`][sys-asm-main]).

A registration has no effect on the validator until the migration fork. Apart from the replacement check in `registerPQMaterial`, no Lido contract acts on the stored PQ material, and `getSigningKeys` keeps returning BLS public keys.

### Staking modules: registration and PQ material storage

Of the staking modules, this LIP changes only those that work with `0x02` withdrawal credentials. They share the `BaseModule` code ([LIP-33][lip-33]), to which [LIP-42][lip-42] adds a record of each key's exit. This LIP adds four functions, one role, and storage for PQ material and announcements.

```solidity
struct PQMaterial {
    bytes32 xmssPubkey;   // first 32 bytes of the PQ material: the leanXMSS public key
    bytes32 vrfData;      // other 32 bytes; EIP-8483 names VRF data as their intended use
}

struct PQRegistration {
    uint256 keyIndex;     // index of the key in the key list of the node operator
    PQMaterial pqMaterial;
    bytes proof;          // leanXMSS proof of possession, 2,404 bytes
}

/// @notice Stores PQ material for deposited keys of a node operator
///         and sends one registration request for each key.
/// @param nodeOperatorId ID of the node operator
/// @param registrations Key index, PQ material and proof of possession for each key
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function registerPQMaterial(
    uint256 nodeOperatorId,
    PQRegistration[] calldata registrations,
    address refundRecipient
) external payable;

/// @notice Returns the stored PQ material for a range of key indexes.
/// @param nodeOperatorId ID of the node operator
/// @param startIndex Index of the first key
/// @param keysCount Number of keys
/// @return PQ material of each key. Both fields are zero for a key without PQ material
///         and for an index outside the key list of the node operator
function getPQMaterial(
    uint256 nodeOperatorId,
    uint256 startIndex,
    uint256 keysCount
) external view returns (PQMaterial[] memory);

/// @notice Announces that a node operator is going to replace stored PQ material.
///         After 7 days, `registerPQMaterial` accepts the replacement for 3 days.
/// @param nodeOperatorId ID of the node operator
function announcePQReplacement(uint256 nodeOperatorId) external;

/// @notice Cancels the announcement of a node operator. The caller is the owner address
///         or a holder of `CANCEL_PQ_REPLACEMENT_ROLE`.
/// @param nodeOperatorId ID of the node operator
function cancelPQReplacement(uint256 nodeOperatorId) external;
```

The staking module stores one `PQMaterial` per key, under the key's index. It stores both fields or nothing.

`registerPQMaterial` requires all of the following:

- The staking module works with `0x02` withdrawal credentials.
- `msg.sender` is the node operator's owner address.
- `registrations` is not empty and contains no key index twice.
- Each key index refers to a deposited key that the staking module has not recorded as exited or withdrawn.
- No `xmssPubkey` and no `vrfData` is zero.
- If the call replaces the PQ material of a key, the node operator announced the replacement 7 to 10 days earlier (see [Replacement of stored PQ material](#replacement-of-stored-pq-material)).

The call then does two things:

1. For each item of `registrations`, in array order, it stores the key's PQ material and builds a request with the BLS public key from its own storage. It emits `PQMaterialSet` if the key had no PQ material, and `PQMaterialReplaced` for a replacement. If the key already has the same PQ material, the staking module writes nothing and emits no event, and the request is still sent.
2. It sends the batch to the PQ registration gateway in one call, with all of `msg.value`. The refund goes to `refundRecipient`, or to `msg.sender` if `refundRecipient` is the zero address.

The call is atomic. If a check fails, or if the gateway or the registration contract reverts for any request, the staking module stores nothing and the caller loses only gas.

`registerPQMaterial` does not change the staking module's nonce, because a registration does not change deposit data. It also works while the staking module is paused.

#### Replacement of stored PQ material

A replacement is a registration that changes the PQ material of a key that already has some. It takes two steps. The node operator first announces it by calling `announcePQReplacement` from the owner address, then waits 7 days. After that, `registerPQMaterial` accepts new PQ material for any of the node operator's keys for 3 days. Once this replacement window closes, a replacement needs a new announcement. Sending the same PQ material again is not a replacement and needs no announcement.

The window opens exactly 7 days after the announcement and closes exactly 3 days later, and both moments are inside it. The 7 and 3 days are constants of the implementation.

Only the node operator's owner address can call `announcePQReplacement`. The function records the time and emits `PQReplacementAnnounced`. Calling it again replaces the earlier announcement and restarts the 7 days.

`cancelPQReplacement` removes an announcement and emits `PQReplacementCancelled`. It reverts if there is no announcement. The node operator can call it from the owner address, and so can the staking module's committee, which holds `CANCEL_PQ_REPLACEMENT_ROLE`.

Both functions work while the staking module is paused. Changing the owner address does not cancel an announcement.

![Timeline of a replacement. The node operator announces it on day 0. The replacement is closed for 7 days, open for 3 days, and closed again from day 10. Until day 10, the node operator can exit the validators, and the owner address or the staking module's committee can cancel the announcement.](./assets/lip-46/replacement_timeline.png)

*Figure 3. Replacement of stored PQ material.*

### PQ registration gateway

The PQ registration gateway is a new contract in Lido core. One gateway serves all staking modules, and nothing else can call the registration entry point of `WithdrawalVault`. It handles the fee, reads addresses and pauses the same way `TriggerableWithdrawalsGateway` does ([LIP-30][lip-30]).

```solidity
/// @notice Sends PQ registration requests to the registration contract
///         through `WithdrawalVault`.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, 64 bytes each
/// @param proofs Proofs of possession, 2,404 bytes each
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function addPQRegistrationRequests(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    bytes[] calldata proofs,
    address refundRecipient
) external payable;
```

Only a holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE` can call the function. The gateway knows nothing about node operators or keys, and it does not check what a request contains. It handles the fee in three steps:

1. It reads the fee for one request from `WithdrawalVault` and reverts if `msg.value` is less than that fee times the number of requests.
2. It sends all requests to `WithdrawalVault` in one call, with exactly the total fee.
3. It returns the rest of `msg.value` to the refund recipient.

The gateway's ETH balance is the same before and after the call.

The gateway keeps the address of `LidoLocator` as an immutable value and reads the address of `WithdrawalVault` from it.

The gateway uses `PausableUntil`. While it is paused, the call reverts. A pause does not touch the requests that the registration contract already holds.

Apart from the pause, the gateway has no state that opens or closes registrations, and it does not limit the number of requests.

### WithdrawalVault

The registration contract records its caller as the request's source address, so `WithdrawalVault` has to call the registration contract itself. The new code follows the two entry points that `WithdrawalVault` already has for withdrawal requests and consolidation requests.

```solidity
address public immutable PQ_REGISTRATION_GATEWAY;

/// @notice Sends PQ registration requests to the registration contract.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, 64 bytes each
/// @param proofs Proofs of possession, 2,404 bytes each
function addPQRegistrationRequests(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    bytes[] calldata proofs
) external payable;

/// @return Current fee of the registration contract for one request
function getPQRegistrationRequestFee() external view returns (uint256);
```

Only `PQ_REGISTRATION_GATEWAY` can call `addPQRegistrationRequests`. The function reads the fee once and reverts if `msg.value` is not exactly that fee times the number of requests. It then sends the requests through the [request library](#request-library). It returns no ETH and does not check what a request contains. The entry point has the `preservesEthBalance` modifier, so the ETH balance of `WithdrawalVault` is the same before and after the call.

### Request library

`WithdrawalVault` and `StakingVault` send registration requests through the same library of internal functions. Each contract checks its own caller and the total fee before it calls the library.

- **Address.** The library keeps the registration contract's address as a constant. EIP-8483 has not assigned the address yet.
- **Fee.** The library reads the fee by calling the registration contract with empty calldata. The read reverts if the call fails or does not return exactly 32 bytes.
- **Lengths.** The library checks that every BLS public key is 48 bytes, every PQ material is 64 bytes and every proof of possession is 2,404 bytes. It also checks that the three arrays have the same length and are not empty.
- **Requests.** The calling contract passes the fee for one request. For each request, the library calls the registration contract with that fee. The calldata is the BLS public key, the PQ material and the proof of possession, in this order. If a call fails, the library reverts with the calldata of the failed request.

A registration call reverts as long as the registration contract has no code at its address, because the fee read fails. It also reverts while the registration contract's queue is disabled, a state that EIP-8483 reserves for the migration fork ([EIP-8483, "System call"][eip-8483-system-call]).

If the fee rises inside a batch, the whole call reverts (see [Failure Modes](#failure-modes)).

### StakingVault

Each `StakingVault` contract is the withdrawal address of its own validators, so it sends the requests itself. This LIP adds one function. Its caller rule and fee handling are the same as in `ejectValidators`.

```solidity
/// @notice Sends PQ registration requests for validators of the vault
///         to the registration contract.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, 64 bytes each
/// @param proofs Proofs of possession, 2,404 bytes each
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function registerPQMaterial(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    bytes[] calldata proofs,
    address refundRecipient
) external payable;
```

Only the vault's node operator can call the function. The call reverts if `msg.value` is zero or an array is empty. The function reads the fee for one request and reverts if `msg.value` does not cover that fee for all requests. It sends the requests through the request library and returns the rest of `msg.value` to the refund recipient.

The function differs from the staking module path in three ways:

- `StakingVault` has no getter for the fee. The caller reads the fee from the registration contract.
- The function has no pause, as `ejectValidators` has none.
- `StakingVault` keeps no list of its validators and stores no PQ material. If a request names a validator with a different withdrawal address, the consensus layer ignores it and the fee is lost.

### Events

Registration produces a request event on both paths, and storage events in a staking module. The gateway emits no event for a request.

```solidity
/// @notice Emitted by the request library for each request
///         that it sends to the registration contract.
/// @param pubkey BLS public key of the validator (indexed: the topic is its hash)
/// @param request Exact calldata for the registration contract: the BLS public key,
///        the PQ material and the proof of possession, 2,516 bytes in total
event PQRegistrationRequestAdded(bytes indexed pubkey, bytes request);
```

The contract that sends the request emits the event: `WithdrawalVault` for a staking module's validator, and the `StakingVault` contract for an stVault's validator. The event is in the ABI of both contracts.

```solidity
/// @notice Emitted when a staking module stores PQ material for a key that had none.
event PQMaterialSet(
    uint256 indexed nodeOperatorId,
    uint256 indexed keyIndex,
    bytes pubkey,
    bytes32 xmssPubkey,
    bytes32 vrfData
);

/// @notice Emitted when a staking module replaces the PQ material of a key.
///         Carries the new PQ material.
event PQMaterialReplaced(
    uint256 indexed nodeOperatorId,
    uint256 indexed keyIndex,
    bytes pubkey,
    bytes32 xmssPubkey,
    bytes32 vrfData
);

/// @notice Emitted when a node operator announces a replacement.
event PQReplacementAnnounced(uint256 indexed nodeOperatorId);

/// @notice Emitted when an announcement is cancelled.
event PQReplacementCancelled(uint256 indexed nodeOperatorId);
```

`PQMaterialSet` and `PQMaterialReplaced` carry the validator's BLS public key as `pubkey`, so a reader can match them with the request event and the registration contract's log.

### LidoLocator and CircuitBreaker

A new implementation of `LidoLocator` adds the address of the PQ registration gateway, with the getter `pqRegistrationGateway()`. The staking modules read the address from there. `WithdrawalVault` keeps it as an immutable value.

The DAO registers the gateway in `CircuitBreaker` ([LIP-34][lip-34]) with the same pauser committee as `TriggerableWithdrawalsGateway`.

### Roles

The gateway's pause and resume roles have the same holders as those of `TriggerableWithdrawalsGateway` ([LIP-30][lip-30], [LIP-34][lip-34]).

| Role | Contract | Holder | Allows |
|---|---|---|---|
| `DEFAULT_ADMIN_ROLE` | PQ registration gateway | Aragon Agent | Grant and revoke the other roles of the gateway |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | PQ registration gateway | Each staking module with `0x02` withdrawal credentials | Call `addPQRegistrationRequests` |
| `PAUSE_ROLE` | PQ registration gateway | `CircuitBreaker`, Reseal Manager of Dual Governance | Pause the gateway |
| `RESUME_ROLE` | PQ registration gateway | Reseal Manager of Dual Governance | Resume the gateway |
| `CANCEL_PQ_REPLACEMENT_ROLE` | Each staking module with `0x02` withdrawal credentials | Committee of the staking module | Call `cancelPQReplacement` for any node operator |

### Off-chain components

The off-chain parts cover the consensus layer's checks, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP never learn whether the consensus layer accepted a request. So Lido needs registration monitoring for the validators of its staking modules and of the stVaults connected to `VaultHub`.

Registration monitoring forecasts whether the consensus layer will accept each queued request ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]). After activation, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request.

For a staking module's validator, registration monitoring compares the PQ material stored in the staking module with the forecast or with the beacon state. It reports every difference, every ignored request, every change of stored PQ material and every announced replacement. It should also report malformed PQ material, and any leanXMSS public key or BLS public key that appears more than once among Lido validators.

#### Operator interfaces

The staking modules' interface, the stVaults interface and the stVaults command-line tool each get a registration flow.

Before an interface sends the call, it should run the same checks as the contracts and the consensus layer, and it should verify each proof of possession. It should not block a call that re-sends PQ material that the consensus layer already holds for the same validator (see [Failure Modes](#failure-modes)).

#### Node operators

- The PQ material and the proof of possession are public. They appear in the calldata and in the Lido events, and the PQ material also appears in the registration contract's log. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- A node operator should send more ETH than the expected total fee, because the fee can change before the transaction is included. Whatever is left goes back to the refund recipient.
- A node operator should use a leanXMSS key for one validator on one chain only. Every proof of possession is signed with the same leaf of the key, and a leaf must sign only once.
- To replace a validator's PQ material in a staking module, the node operator first calls `announcePQReplacement` from the owner address and waits 7 days. The new PQ material needs a new leanXMSS key, even if only the VRF data changes. The consensus layer ignores a request whose leanXMSS public key is already in a registration, including the same validator's own registration.
- A node operator should watch for replacement announcements that it did not make. Such an announcement is a sign that the owner address has been stolen.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the entry point and the gateway address. A new `finalizeUpgrade_vN` function raises its contract version by one | `WithdrawalsManagerProxy`, existing |
| Staking modules with `0x02` withdrawal credentials | New implementations with the four functions, the role and the storage of this LIP | `OssifiableProxy`, existing |
| `StakingVault` | New implementation with `registerPQMaterial` | `PinnedBeaconProxy` behind one beacon. One beacon upgrade changes all `StakingVault` contracts that are not ossified |
| `LidoLocator` | New implementation with the gateway address | `OssifiableProxy`, existing |

The upgrades do not change any existing storage layout. The staking modules get new storage for the PQ material and the announcements. `WithdrawalVault` gets one immutable value and no new storage.

**A new gateway.** `WithdrawalVault` keeps the gateway address as an immutable value. So replacing the gateway takes a new implementation of `WithdrawalVault`, a new implementation of `LidoLocator` with the new address, and role grants for the new gateway.

**Change of the request library.** The request library is internal code of `WithdrawalVault` and `StakingVault`. Any change to it, such as a new size of the proof of possession, takes new implementations of both contracts.

**Switch-off.** The staking modules' registration path stops when the DAO revokes `ADD_PQ_REGISTRATION_REQUEST_ROLE` from them, or when the registration contract's queue is disabled. Neither needs an upgrade of a staking module.

## Rationale

**Why the owner address registers, with a direct call to the staking module.** The PQ material decides which key signs for the validator after the migration fork, so the right to register belongs to the owner address. That address can already change the node operator's other address, and it is the only one that `voluntaryEject` accepts. The node operator calls the staking module directly. If the gateway were the entry point, a fault in it could write PQ material for any node operator. This makes the owner address as sensitive as the validator keys (see [A stolen owner address](#a-stolen-owner-address)).

**Why one gateway serves all staking modules, without a limit.** `WithdrawalVault` takes each kind of request from a single gateway. A limit would block honest registrations shortly before the migration fork. In exchange, a staking module that holds the role can send a request for another staking module's validator (see [A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`](#a-holder-of-add_pq_registration_request_role)).

**Why the staking module stores the PQ material at registration.** After the migration fork, the consensus layer ignores any request that names a validator by its BLS public key ([consensus-specs `pq` branch, `process_withdrawal_request`][pq-withdrawal-request]). The migration fork can come at short notice. Without stored PQ material, Lido could not send an exit request until a consensus layer proof brought the new public key on chain. The cost is that a new format of the leanXMSS key needs an upgrade of the staking modules.

**Why the node operator of an stVault registers, and nothing is stored.** The node operator holds the validator keys, and letting the vault owner register would take changes in `VaultHub` and a new `Dashboard`. `StakingVault` stores nothing because every one of its functions that acts on a validator gets the public key from the caller. As a result, stVault requests exist only in logs (see [Known Issues](#known-issues)).

**Why the request event carries the proof of possession.** The migration fork changes how every validator signs, and nobody knows yet what the registration data will be needed for later. So Lido logs each request in full, as `WithdrawalVault` does for its other requests. Neither the registration contract nor the staking module keeps the proof, which makes the event its only source besides the calldata. An interface can take the proof from the event to repeat a registration, and anyone can check every Lido registration again, for example after a fault is found in the proof check. The cost is 2,516 bytes of log data per key.

**Why a replacement has a delay.** Without a delay, a thief who holds the owner address could replace the PQ material in the last blocks before the migration fork, when nobody can react. With the delay, the announcement is on chain for 7 days before a replacement is possible. In that time the node operator can exit the validators, or the staking module's committee can cancel the announcement. The replacement window is only 3 days long because a thief can also use an announcement that the node operator made earlier. An honest correction of stored PQ material also takes at least 7 days (see [Failure Modes](#failure-modes)).

## Security Considerations

### Threat model

A registration is secure only if four assumptions hold:

- The consensus layer accepts a request only if its source address is the validator's withdrawal address ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]).
- The registration contract verifies the proof of possession and records its caller as the source address.
- A staking module that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` takes each BLS public key from its own storage.
- No two deposited keys have the same BLS public key. If two did, each of the two node operators could register PQ material for the same validator.

### Who can register

The proof of possession ties the leanXMSS public key to the BLS public key and to the chain. It does not authorize the caller ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a Lido validator the source address is a Lido contract, so it is the Lido contracts that authorize the caller: the owner address in a staking module, and the vault's node operator in `StakingVault`. If a node operator's owner address changes, the right to register goes to the new address.

Copying a request from the calldata does not help a third party. The consensus layer ignores a copy sent from a different source address. The registration contract rejects a copy made for a different validator, because the proof of possession covers the BLS public key.

### A stolen owner address

A thief who holds a node operator's owner address can register their own PQ material for that node operator's validators. After the migration fork, the thief signs for those validators and can get them slashed, but cannot withdraw the stake.

Replacing stored PQ material takes a public announcement and a 7-day delay. That gives the node operator time to exit the validators, which does not need the owner address: a voluntary exit needs only the validator key, and it removes the registration ([consensus-specs feature, `initiate_validator_exit`][cs-validator-exit]). The staking module's committee can also cancel the announcement, but it cannot write PQ material, and the thief can announce again.

The announcement rule does not cover two cases. A key with no PQ material yet needs no announcement, so a thief can register it immediately, even in the last blocks before the migration fork. EIP-8483 lets the migration fork ignore late requests, but no such point is defined ([EIP-8483, "Overwriting before the migration fork"][eip-8483-overwriting-before-the-migration-fork]). And if the node operator has announced a replacement, the thief can use the same replacement window. The node operator can close the window early by cancelling the announcement.

stVaults have no delay, and a vault's node operator address cannot be changed. If it is stolen, the vault owner can exit the validators before the migration fork.

### A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration request for any validator whose withdrawal address is `WithdrawalVault`. The request needs only a valid proof of possession for a leanXMSS key that the sender chooses. So the role controls the registration of every such validator with `0x02` withdrawal credentials. It has no rate limit and is not limited to one staking module. The DAO grants the role, and only to the staking modules.

A wrong registration is public and has no effect before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway. The gateway cannot write to a staking module's storage. Only the staking module writes its PQ material, and only for the node operator's owner address.

### ETH flows

`WithdrawalVault` receives all withdrawals of the staking modules' validators. Its new entry point sends ETH only to the registration contract, and only the fee (see [WithdrawalVault](#withdrawalvault)).

The refund is a call to the refund recipient. It is the last thing the gateway does, as in `TriggerableWithdrawalsGateway`, and the last thing `StakingVault` does. The staking module writes its storage before it calls the gateway and does nothing after the gateway returns. So a call to `registerPQMaterial` from inside the refund is a separate registration with all its checks.

### Unchecked VRF data

A validator with wrong VRF data cannot propose a valid block after the migration fork, and by then it cannot change the VRF data. The migration fork uses the second 32 bytes of the PQ material as the VRF root ([consensus-specs `pq` branch, `compute_validators`][pq-compute-validators]). No contract checks these bytes, except that a staking module rejects a zero value, and the proof of possession does not cover them. Whether to check them is an [open question](#open-questions).

### Denial of service

A third party can interfere with a registration in two ways:

- **A higher fee in a block.** After activation, a third party can push the fee up with its own requests, and a batch in the same block can then revert (see [Failure Modes](#failure-modes)). The third party pays the fee and needs a valid proof of possession for every request.
- **Requests of other parties in the queue.** A third party can add its own requests to the registration contract's queue. After activation, the consensus layer processes a limited number of requests per block, so these requests delay the ones behind them. They cannot remove or change a Lido registration. The consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations.

## Failure Modes

**The stored PQ material differs from the consensus layer.** Either the consensus layer ignored the request, or the staking module holds wrong PQ material. Nothing changes for the validator before the migration fork, and registration monitoring reports the difference. If the stored PQ material is correct, the node operator sends it again, with no announcement. If it is wrong, the node operator announces a replacement and registers the correct PQ material 7 days later.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later.

**The fee rises inside a batch.** After activation, the number of requests in the current block can pass the registration contract's target while a batch is being sent. This is more likely when many node operators register in the same blocks, for example shortly before the migration fork. A later request in the batch can then carry too little ETH, and the whole call reverts. Because the call is atomic, the caller loses only gas. The caller can send the batch again in another block, or send a smaller one.

**The gateway is paused shortly before the migration fork.** The pauser committee, or someone who controls it, pauses the gateway. While the gateway is paused, no validator of the staking modules can register or change its registration, and a validator with no registration at the migration fork exits. stVaults are not affected. The gateway emits `Paused` with the duration of the pause. The Reseal Manager holds `RESUME_ROLE`, and resuming before the pause ends takes a DAO vote. Otherwise the pause ends after its duration, unless the Reseal Manager extends it.

## Known Issues

- **Validators with `0x01` withdrawal credentials cannot register.** They exit at the migration fork. Before that, their stake can move to a validator with `0x02` withdrawal credentials, and that validator can register.
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss an announcement or a registration that somebody else made.
- **No Lido contract stores the requests of stVaults.** They exist only in the calldata, in the request events and in the registration contract's log.
- **Ossified vaults.** An ossified `StakingVault` contract keeps the implementation it had when it was ossified. If that implementation has no `registerPQMaterial`, the node operator cannot register, the vault's validators exit at the migration fork, and their balance returns to the vault. An ossified `StakingVault` contract cannot be connected to `VaultHub`.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator cannot register. The same node operator cannot call `voluntaryEject` today.
- **A late request is lost.** The consensus layer never processes a request that is still queued at the migration fork. This includes a request from the last execution block before it.
- **A correction needs 7 days.** A node operator who finds wrong PQ material less than 7 days before the migration fork cannot replace it, unless a replacement is already announced.

## Open Questions

> [!NOTE]
> This section is temporary: it is removed before the status of the LIP changes.

- **Check of the VRF data.** TBD. What the check is and where it runs depend on what key generation tooling exports. The content of the registration call and the check in the operator interfaces depend on this decision.

## Links

**Normative.** An implementation of this LIP needs these documents.

- [EIP-8483: Post-Quantum Material Registration][eip-8483] (Draft, at `edba685d`)
- [consensus-specs, `specs/_features/eip8483`][cs-feature] (work-in-progress feature without an activation epoch, at `070cfc8d`)
- [sys-asm#60: registration contracts][sys-asm-main] (open pull request, at `8613ef5b`)
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]
- [LIP-34: CircuitBreaker — Programmable panic layer][lip-34]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]

**Informative.**

- [consensus-specs, `pq` branch, `specs/_features/pq`][pq-branch] (migration fork, work-in-progress draft, at `ce96e033`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-8483]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md
[eip-8483-abstract]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#abstract
[eip-8483-replacing]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#replacing-instead-of-dropping-existing-registrations
[eip-8483-authorization-by-source-address]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#authorization-by-source-address
[eip-8483-ignored-requests]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#ignored-requests
[eip-8483-overwriting-before-the-migration-fork]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#overwriting-before-the-migration-fork
[eip-8483-public-pq-material]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#public-pq-material
[eip-8483-requests-queued-before-activation]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#requests-queued-before-activation
[eip-8483-system-call]: https://github.com/ethereum/EIPs/blob/edba685d7f9a99910c0b5bb5d8c99ffd58e9f56d/EIPS/eip-8483.md#system-call
[cs-feature]: https://github.com/ethereum/consensus-specs/tree/070cfc8d5c40a2001a360b8f859269e29b50bada/specs/_features/eip8483
[cs-validator-request]: https://github.com/ethereum/consensus-specs/blob/070cfc8d5c40a2001a360b8f859269e29b50bada/specs/_features/eip8483/beacon-chain.md#new-process_validator_pq_registration_request
[cs-validator-exit]: https://github.com/ethereum/consensus-specs/blob/070cfc8d5c40a2001a360b8f859269e29b50bada/specs/_features/eip8483/beacon-chain.md#modified-initiate_validator_exit
[pq-branch]: https://github.com/ethereum/consensus-specs/tree/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq
[pq-fork-introduction]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/fork.md#introduction
[pq-compute-validators]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/fork.md#new-compute_validators
[pq-withdrawability-delay]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/beacon-chain.md#time-parameters-1
[pq-withdrawal-request]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/beacon-chain.md#modified-process_withdrawal_request
[sys-asm-main]: https://github.com/ethereum/sys-asm/blob/8613ef5bd861c9a93773372be1e2b500fe3505bb/src/pq_validator_registrations/main.eas

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-34]: ./lip-34.md
[lip-42]: ./lip-42.md
