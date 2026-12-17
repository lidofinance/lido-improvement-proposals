---
lip: 46
title: PQ Material Registration for Staking Modules
status: WIP
author: Vladimir Gorkavenko (@vgorkavenko), Dmitry Gusakov (@dgusakov)
discussions-to: TBD
created: 2026-12-04
---

# LIP-46. PQ Material Registration for Staking Modules

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [Links](#links) gives their current state and versions.

## Simple Summary

Ethereum plans to move validator signatures from BLS to post-quantum signatures. Before the move, [EIP-8483][eip-8483] lets a validator's withdrawal address register post-quantum (PQ) material for that validator. For a validator of a Lido staking module, the withdrawal address is a Lido contract. The node operator holds the validator keys but cannot send the registration.

This proposal lets node operators register PQ material for their validators, with a sweep threshold that Lido sets for each staking module. It also lets an address that the DAO appoints register validators to be consolidated into other validators at the migration fork.

**Scope.** This LIP changes these parts of the protocol:

- Each staking module whose node operators register gets a PQ registration adapter, a new contract that takes its node operators' registrations.
- A new fork-consolidation adapter takes fork-consolidations into the validators of one staking module.
- A new PQ registration gateway passes the adapters' requests to `WithdrawalVault`.
- `WithdrawalVault` gets two functions that send registration and fork-consolidation requests.
- The staking modules' operator interfaces get a registration flow.
- Lido gets registration monitoring, which tracks the registrations of these validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request that lets a validator's withdrawal address (the execution address in its withdrawal credentials) commit PQ material for that validator. The PQ material starts with a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). EIP-8483 gives the rest no meaning, but says it is intended for verifiable random function (VRF) data ([EIP-8483, Abstract][eip-8483-abstract]).

A request also carries a sweep threshold, and there is a second kind of request, the fork-consolidation ([EIP-8483, Abstract][eip-8483-abstract] and [consensus-specs, `ValidatorPQRegistrationRequest`][cs-request]). A fork-consolidation registers no PQ material. It registers the validator to be consolidated into a target validator at the migration fork. Unlike an EIP-7251 consolidation, it consumes no churn ([consensus-specs, Izar, `process_validator_pq_registrations`][izar-process-registrations]).

The consensus layer keeps one registration per validator, and a later request overwrites it, whether or not either is a fork-consolidation. It removes the registration when the validator initiates an exit or becomes the source of a pending EIP-7251 consolidation ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]). How the registrations are used is left to a later fork, which EIP-8483 calls the migration fork ([EIP-8483, "Replacing instead of dropping existing registrations"][eip-8483-replacing]).

The consensus layer authorizes a request by where it comes from: it accepts a request only if the source address is the validator's withdrawal address ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). The validator also needs execution (`0x01` or `0x02`) withdrawal credentials, and the consensus layer ignores a request that fails any of its other checks ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).

For a validator of a Lido staking module, the withdrawal address is `WithdrawalVault`. It cannot send an EIP-8483 request today, so no such validator can register PQ material, whatever its node operator does.

The node operator chooses the PQ material: it generates the leanXMSS key, keeps the secret part, and signs with that key after the migration fork. Lido contracts hold no validator keys. So the protocol needs a path where the node operator supplies the PQ material and the withdrawal address sends the request.

The sweep threshold and fork-consolidations decide how much stake a validator holds after the migration fork, and so how much stake a node operator's bond covers. So Lido sets them, not the node operator.

A validator without a registration cannot stay active after the migration fork. It gets a derived key that nobody can sign with, exits at the migration fork and becomes withdrawable at most 2^14 epochs later ([consensus-specs, Izar, `compute_validators`][izar-compute-validators] and [`UNREGISTERED_VALIDATOR_WITHDRAWABILITY_DELAY`][izar-withdrawability-delay]).

## Specification

### Overview

A registration passes through four contracts in one transaction (Figure 1).

![The registration paths. The owner address or the registrant calls the PQ registration adapter, and an address appointed by the DAO calls the fork-consolidation adapter. Each adapter reads the keys from the staking modules, and the PQ registration adapter also reads the owner address. Each adapter calls the PQ registration gateway, which calls WithdrawalVault, which calls the registration contract. Later, the consensus layer accepts or ignores each request.](./assets/lip-46/registration_paths.png)

*Figure 1. Registration paths.*

Blue: new contract. Grey: Ethereum. Solid arrows: one transaction. Dotted arrow: later, outside that transaction.

A fork-consolidation takes the same path, through the [fork-consolidation adapter](#fork-consolidation-adapter).

This LIP uses these terms:

- **Owner address.** The address that `getNodeOperatorOwner` returns for a node operator. It is the manager address if the node operator has extended manager permissions, and the reward address otherwise.
- **Registrant.** An address that the owner address sets to register PQ material in its place.
- **Registration contract.** The EIP-8483 predeploy that receives validators' requests.
- **Proof of possession.** A leanXMSS signature over the chain, the BLS public key and the leanXMSS public key. The registration contract verifies it.
- **Sweep threshold.** The balance above which the consensus layer sweeps the excess of a validator's balance after the migration fork. The request carries it in ETH, as two little-endian bytes.
- **Fork-consolidation.** A request whose PQ material is 32 zero bytes followed by the BLS public key of a target validator. It registers the validator to be consolidated into the target at the migration fork. EIP-8483 calls it a consolidation. It is not an [EIP-7251][eip-7251] consolidation, which this LIP always names as such.
- **Deployment.** The moment the registration contract appears at its address. From then on it verifies and queues requests. Before that, a registration call reverts.
- **Activation.** The moment the fork that includes EIP-8483 goes live. From then on the consensus layer processes the queued requests.
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on the consensus layer uses the registrations and no longer processes registration requests.

A request is one of two kinds:

- **A registration** carries the validator's BLS public key, the PQ material, a sweep threshold and a proof of possession.
- **A fork-consolidation** carries the validator's BLS public key and the target's BLS public key. It has no sweep threshold and no proof of possession.

The caller pays ETH for the registration contract's fee.

A successful transaction does not mean that the consensus layer holds the registration. The consensus layer starts to process queued requests only at activation. It checks each request when it processes it, ignores a request that fails a check, and does not refund the fee ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]).

![Timeline with three moments: deployment, activation and the migration fork. Before activation, requests wait in the registration contract's queue, and registration monitoring forecasts. After activation, the consensus layer processes the requests, and registration monitoring reads the beacon state and forecasts.](./assets/lip-46/activation_timeline.png)

*Figure 2. Before and after EIP-8483 activates.*

The Lido contracts in this LIP work the same way in both periods of Figure 2. When EIP-8483 activates, the consensus layer starts to process the requests.

A registration has no effect on the validator until the migration fork.

### PQ registration adapter

Each staking module whose node operators register gets its own PQ registration adapter. It keeps three immutable values: the address of `LidoLocator`, the staking module's address and the sweep threshold for the module's validators. It reads node operators and keys through the `BaseModule` interface ([LIP-33][lip-33]). It reads the gateway's address from `WithdrawalVault`, which it finds through `LidoLocator`.

| Staking module | Sweep threshold | Reason |
|---|---|---|
| Community Staking Module, `0x01` withdrawal credentials | 32 ETH | Keeps today's sweep above 32 ETH |
| Community Staking Module, `0x02` withdrawal credentials | 2048 ETH | Keeps the bond-to-stake ratio |
| Curated Module v2 | 8192 ETH | Maximum effective balance of [EIP-8561][eip-8561] |

```solidity
struct PQRegistration {
    uint256 keyIndex;     // index of the key in the key list of the node operator
    bytes pqData;         // PQ material
    bytes signature;      // leanXMSS proof of possession
}

/// @notice Sends one registration request for each listed key of a node operator.
/// @param nodeOperatorId ID of the node operator
/// @param registrations Key index, PQ material and proof of possession for each key
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function registerPQMaterial(
    uint256 nodeOperatorId,
    PQRegistration[] calldata registrations,
    address refundRecipient
) external payable;

/// @notice Sets the registrant of a node operator. Zero address: no registrant.
/// @param nodeOperatorId ID of the node operator
/// @param registrant Address that can call `registerPQMaterial` for the node operator
function setRegistrant(uint256 nodeOperatorId, address registrant) external;

/// @param nodeOperatorId ID of the node operator
/// @return Registrant that the current owner address has set, or the zero address
function getRegistrant(uint256 nodeOperatorId) external view returns (address);

/// @return Sweep threshold that the adapter sends with every request
function SWEEP_THRESHOLD() external view returns (uint16);
```

Only the node operator's owner address can call `setRegistrant`. The adapter stores the registrant per node operator and owner address, so a registrant stops working when the owner address changes, and works again if that address becomes the owner address again.

`registerPQMaterial` requires all of the following:

- `msg.sender` is the node operator's owner address or its registrant.
- `registrations` is not empty and contains no key index twice.
- Each key index is lower than the node operator's number of deposited keys.

The adapter does not check whether a key has exited or been withdrawn. The consensus layer ignores a request for a validator that has initiated an exit, and the caller loses the fee.

The call then does two things:

1. For each item of `registrations`, in array order, it reads the key's BLS public key from the staking module, builds a request with `SWEEP_THRESHOLD` and emits `PQRegistrationRequested`.
2. It sends the batch to the PQ registration gateway in one call, with all of `msg.value`. As the refund recipient it passes `refundRecipient`, or its own `msg.sender` if `refundRecipient` is the zero address.

The call is atomic. If a check fails, or if the gateway or the registration contract reverts for any request, no request is sent and the caller loses only gas.

The adapter only reads from the staking module, so a registration works while the staking module is paused.

The adapter uses `PausableUntil`, with the same pause and resume functions as the gateway. While it is paused, `registerPQMaterial` reverts, and the other adapters keep working. A gateway pause stops all adapters.

### Fork-consolidation adapter

The fork-consolidation adapter takes fork-consolidations from the holder of `REGISTER_FORK_CONSOLIDATION_ROLE`. It keeps three immutable values: the address of `LidoLocator` and two staking module IDs. The first ID is that of the target staking module, whose validators are targets and sources. The second is that of a second source staking module, whose validators are only sources. It reads each staking module's address from `StakingRouter`, which it finds through `LidoLocator`. It reads the target staking module's keys through the `BaseModule` interface and the second source staking module's keys through the `NodeOperatorsRegistry` interface. It reads the gateway's address the same way as a PQ registration adapter.

The second source staking module is optional. If the adapter is deployed with zero as its ID, it accepts only sources of the target staking module.

```solidity
struct ForkConsolidation {
    uint256 sourceModuleId;        // ID of the source's staking module
    uint256 sourceNodeOperatorId;  // ID of the source's node operator
    uint256 sourceKeyIndex;        // index of the source key in its node operator's key list
    uint256 targetNodeOperatorId;  // ID of the target's node operator in the target staking module
    uint256 targetKeyIndex;        // index of the target key in its node operator's key list
}

/// @notice Sends one fork-consolidation request for each item.
/// @param forkConsolidations Source key and target key for each request
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function registerForkConsolidations(
    ForkConsolidation[] calldata forkConsolidations,
    address refundRecipient
) external payable;
```

Only a holder of `REGISTER_FORK_CONSOLIDATION_ROLE` can call `registerForkConsolidations`. The call requires all of the following:

- `forkConsolidations` is not empty and contains no source twice, where a source is its module ID, node operator ID and key index.
- Each source module ID is that of the target staking module, or that of the second source staking module if the adapter keeps a nonzero one.
- Each source key index and each target key index is lower than its node operator's number of deposited keys.

For each item, in array order, the adapter reads both BLS public keys and emits `ForkConsolidationRequested`. Several items can name the same target. It then sends the batch to the gateway in one call to `addPQConsolidationRequests`, with all of `msg.value`. The refund works as in a PQ registration adapter.

The adapter puts no limit on which keys consolidate into which. It does not check that the target is another validator, active and registered for itself: the consensus layer ignores a fork-consolidation that fails these checks. The role holder should send a fork-consolidation only after the consensus layer holds the target's own registration.

The adapter uses `PausableUntil`, like a PQ registration adapter.

### PQ registration gateway

The PQ registration gateway is a new contract in Lido core. One gateway serves all adapters, and nothing else can call the two new entry points of `WithdrawalVault`. It handles the fee, reads addresses and pauses the same way `TriggerableWithdrawalsGateway` does ([LIP-30][lip-30]).

```solidity
/// @notice Sends PQ registration requests to the registration contract
///         through `WithdrawalVault`.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, one for each BLS public key
/// @param sweepThresholds Sweep thresholds, one for each BLS public key
/// @param signatures Proofs of possession, one for each BLS public key
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function addPQRegistrationRequests(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    uint16[] calldata sweepThresholds,
    bytes[] calldata signatures,
    address refundRecipient
) external payable;

/// @notice Sends fork-consolidation requests to the registration contract
///         through `WithdrawalVault`.
/// @param sourcePubkeys BLS public keys of the validators to consolidate, 48 bytes each
/// @param targetPubkeys BLS public keys of the targets, one for each source
/// @param refundRecipient Receiver of the unspent ETH. Zero address: `msg.sender`
function addPQConsolidationRequests(
    bytes[] calldata sourcePubkeys,
    bytes[] calldata targetPubkeys,
    address refundRecipient
) external payable;
```

Only a holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE` can call `addPQRegistrationRequests`, and only a holder of `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can call `addPQConsolidationRequests`. The gateway knows nothing about node operators or keys, and it does not check what a request contains. Both functions handle the fee in three steps:

1. It reads the fee for one request from `WithdrawalVault` and reverts if `msg.value` is less than that fee times the number of BLS public keys in the first array.
2. It sends all requests to `WithdrawalVault` in one call, with exactly the total fee.
3. It returns the rest of `msg.value` to the refund recipient.

The gateway's ETH balance is the same before and after the call.

The gateway keeps the address of `LidoLocator` as an immutable value and reads the address of `WithdrawalVault` from it.

The gateway uses `PausableUntil`, with the `pauseFor`, `pauseUntil` and `resume` functions of `TriggerableWithdrawalsGateway`. While it is paused, both functions revert. A pause does not touch the requests that the registration contract already holds.

Apart from the pause, the gateway has no state that opens or closes registrations, and it does not limit the number of requests.

### WithdrawalVault

The registration contract records its caller as the request's source address, so `WithdrawalVault` has to call the registration contract itself. The new code follows the two entry points that `WithdrawalVault` already has for withdrawal requests and EIP-7251 consolidation requests.

```solidity
address public immutable PQ_REGISTRATION_GATEWAY;
address public immutable PQ_REGISTRATION_REQUEST;

/// @notice Sends PQ registration requests to the registration contract.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, one for each BLS public key
/// @param sweepThresholds Sweep thresholds, one for each BLS public key
/// @param signatures Proofs of possession, one for each BLS public key
function addPQRegistrationRequests(
    bytes[] calldata pubkeys,
    bytes[] calldata pqData,
    uint16[] calldata sweepThresholds,
    bytes[] calldata signatures
) external payable;

/// @notice Sends fork-consolidation requests to the registration contract.
/// @param sourcePubkeys BLS public keys of the validators to consolidate, 48 bytes each
/// @param targetPubkeys BLS public keys of the targets, one for each source
function addPQConsolidationRequests(
    bytes[] calldata sourcePubkeys,
    bytes[] calldata targetPubkeys
) external payable;

/// @return Current fee of the registration contract for one request
function getPQRegistrationRequestFee() external view returns (uint256);
```

Only `PQ_REGISTRATION_GATEWAY` can call `addPQRegistrationRequests` and `addPQConsolidationRequests`. Each function reads the fee once and reverts if `msg.value` is not exactly that fee times the number of requests. It then sends the requests through the [request library](#request-library). It returns no ETH and does not check what a request contains. Both entry points have the `preservesEthBalance` modifier, so the ETH balance of `WithdrawalVault` is the same before and after the call.

### Request library

`WithdrawalVault` sends both kinds of request through a library of internal functions. It checks its caller and the total fee before it calls the library.

- **Address.** `WithdrawalVault` keeps the registration contract's address as the immutable value `PQ_REGISTRATION_REQUEST`, like the addresses of its other request contracts. It is `VALIDATOR_PQ_REGISTRATION_REQUEST_PREDEPLOY_ADDRESS` of [EIP-8483][eip-8483].
- **Fee.** The library reads the fee by calling the registration contract with empty calldata. The read reverts if the call fails or does not return exactly 32 bytes.
- **Lengths.** The library checks that every BLS public key, every PQ material and every proof of possession has the length that [EIP-8483][eip-8483] gives it. It also checks that the arrays of one call have the same length and are not empty.
- **Requests.** `WithdrawalVault` passes the fee for one request. For each request, the library calls the registration contract with that fee. The calldata of a registration is the BLS public key, the PQ material, the sweep threshold as two little-endian bytes and the proof of possession, in this order. The calldata of a fork-consolidation is the validator's BLS public key, 32 zero bytes and the target's BLS public key. If a call fails, the library reverts with the calldata of the failed request.

A call of either kind reverts as long as the registration contract has no code at its address, because the fee read fails. It also reverts while the registration contract's queue is disabled, a state that EIP-8483 reserves for the migration fork ([EIP-8483, "System call"][eip-8483-system-call]).

### Events

A request produces two events: `PQRegistrationRequested` or `ForkConsolidationRequested` from the adapter, and `PQRegistrationRequestAdded` from `WithdrawalVault`. Within one call, both follow the order of the adapter's input array, so a reader can match them. The gateway emits no event for a request.

**PQ registration adapter**

```solidity
/// @notice Emitted by the adapter for each key of a `registerPQMaterial` call.
/// @param nodeOperatorId ID of the node operator
/// @param keyIndex Index of the key in the key list of the node operator
event PQRegistrationRequested(uint256 indexed nodeOperatorId, uint256 keyIndex);

/// @notice Emitted by the adapter when an owner address sets or removes its registrant.
/// @param nodeOperatorId ID of the node operator
/// @param owner Owner address that made the call
/// @param registrant New registrant, or the zero address
event RegistrantSet(uint256 indexed nodeOperatorId, address indexed owner, address registrant);
```

**Fork-consolidation adapter**

```solidity
/// @notice Emitted by the fork-consolidation adapter for each item of a `registerForkConsolidations` call.
/// @param sourceModuleId Staking module ID of the source key
/// @param sourceNodeOperatorId ID of the source's node operator
/// @param sourceKeyIndex Index of the source key in the key list of its node operator
/// @param targetNodeOperatorId ID of the target's node operator in the target staking module
/// @param targetKeyIndex Index of the target key in the key list of its node operator
event ForkConsolidationRequested(
    uint256 indexed sourceModuleId,
    uint256 indexed sourceNodeOperatorId,
    uint256 sourceKeyIndex,
    uint256 indexed targetNodeOperatorId,
    uint256 targetKeyIndex
);
```

**`WithdrawalVault`**

```solidity
/// @notice Emitted by the request library for each request
///         that it sends to the registration contract.
/// @param pubkey BLS public key of the validator (indexed: the topic is its hash)
/// @param request Exact calldata for the registration contract,
///        of a registration or of a fork-consolidation
event PQRegistrationRequestAdded(bytes indexed pubkey, bytes request);
```

The event is in the ABI of `WithdrawalVault`.

### Freeze before the migration fork

A pauser committee that the DAO sets is the only pauser of the gateway and the adapters. Before the migration fork, the pauser committee pauses the gateway and every adapter with `pauseUntil`, at a time that a DAO vote sets. The pause lasts until after the migration fork.

Only `WithdrawalVault` can send requests for the staking modules' validators, so the pause freezes their registrations. Once the consensus layer has processed the last queued Lido request and that block is finalized, a registration can change before the migration fork only by being removed, when its validator initiates an exit. A registration counts at the migration fork only if it is finalized, so it must be written by the first slot of epoch `IZAR_FORK_EPOCH - 2`, or earlier if finality lags ([consensus-specs, Izar, `remove_unfinalized_pq_registrations`][izar-unfinalized]). The pause must leave time for this. Lido can then prove the registrations and store the leanXMSS public keys before the migration fork. [LIP-49][lip-49] specifies how.

### Roles

The pauser committee holds `PAUSE_ROLE` of the gateway and of every adapter (see [Freeze before the migration fork](#freeze-before-the-migration-fork)). The Aragon Agent holds `RESUME_ROLE`, so only a DAO vote lifts a pause before it ends.

**PQ registration gateway**

| Role | Holder | Allows |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | Each PQ registration adapter | Call `addPQRegistrationRequests` |
| `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` | The fork-consolidation adapter | Call `addPQConsolidationRequests` |
| `PAUSE_ROLE` | Pauser committee | Pause the gateway |
| `RESUME_ROLE` | Aragon Agent | Resume the gateway |

**PQ registration adapters and the fork-consolidation adapter**

| Role | Holder | Allows |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| `REGISTER_FORK_CONSOLIDATION_ROLE` | Set by the DAO (fork-consolidation adapter only) | Call `registerForkConsolidations` |
| `PAUSE_ROLE` | Pauser committee | Pause the adapter |
| `RESUME_ROLE` | Aragon Agent | Resume the adapter |

### Off-chain components

The off-chain parts cover the consensus layer's checks, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP never learn whether the consensus layer accepted a request. So Lido needs registration monitoring for the validators of its staking modules.

Registration monitoring forecasts whether the consensus layer will accept each queued request ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]). After activation, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request and has not initiated an exit.

Registration monitoring reports every ignored request and every request that replaces a validator's PQ material. It should also report malformed PQ material, and any leanXMSS public key or BLS public key that appears more than once among the staking modules' validators.

For fork-consolidations, registration monitoring reports every fork-consolidation whose target is no longer registered for itself. If the target is still not registered for itself at the migration fork, the source exits as unregistered ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]).

#### Operator interfaces

Before an operator interface sends the call, it should run the same checks as the contracts and the consensus layer, and it should verify each proof of possession.

#### Node operators

- The PQ material and the proof of possession are public. They appear in the calldata and in `PQRegistrationRequestAdded`, and the PQ material also appears in the registration contract's log. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- Each request costs the registration contract's fee. The node operator sends the total with the call, and whatever is left goes back to the refund recipient.
- A node operator should use a leanXMSS key for one validator on one chain only. The registration contract accepts a proof of possession at any leaf of the key, and a leaf must sign only once.
- To replace a validator's PQ material, the node operator registers again, with the same leanXMSS key or a new one. The consensus layer ignores a request whose leanXMSS public key is in another validator's registration.
- A new registration replaces a fork-consolidation registered for the same validator.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration adapter | New contract, one for each staking module whose node operators register | Not upgradable, no proxy |
| Fork-consolidation adapter | New contract | Not upgradable, no proxy |
| PQ registration gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the two entry points and the gateway address. A new `finalizeUpgrade_vN` function raises its contract version by one | `WithdrawalsManagerProxy`, existing |

The upgrades do not change any existing storage layout. `WithdrawalVault` gets two immutable values and no new storage.

**A new adapter.** The DAO grants the old adapter's gateway role to the new adapter and revokes it from the old one. The registrants stay in the old adapter, so each owner address sets its registrant again. A new sweep threshold for a staking module takes a new adapter, and each validator registers again to get it. Adding the second source staking module later takes a new fork-consolidation adapter.

**A new gateway.** `WithdrawalVault` keeps the gateway address as an immutable value. So replacing the gateway takes a new implementation of `WithdrawalVault` and role grants for the new gateway. The adapters read the new address from `WithdrawalVault`.

**Change of the request library.** The request library is internal code of `WithdrawalVault`. Any change to it takes a new implementation of `WithdrawalVault`.

**Switch-off.** The registration path stops when the DAO revokes the gateway roles from the adapters, or when the registration contract's queue is disabled. Neither needs an upgrade.

## Rationale

**Why the owner address registers, and can set a registrant.** The PQ material decides which key signs for the validator after the migration fork, so the right to register belongs to the owner address. That address can already change the node operator's other address. An owner address can be a multisig, and a node operator with many keys sends many transactions, so the owner address can hand this task to a registrant. Both addresses are then as sensitive as the validator keys (see [A stolen owner address or registrant](#a-stolen-owner-address-or-registrant)).

**Why one gateway serves all adapters, without a limit.** `WithdrawalVault` takes each kind of request from a single gateway. A limit would block honest registrations shortly before the migration fork. In exchange, an adapter that holds a gateway role can send a request for another staking module's validator (see [A holder of a gateway role](#a-holder-of-a-gateway-role)).

**Why an adapter, and no PQ material in the staking module.** The format of the PQ material belongs to Ethereum's specifications, so this LIP keeps it out of the staking modules' storage and out of the adapter's interface. The adapter needs only what the staking module already returns: the owner address, the keys and the number of deposited keys. So the staking modules stay as they are, and the DAO can replace an adapter without upgrading a staking module. The cost is that no Lido contract holds a validator's PQ material (see [Known Issues](#known-issues)).

**Why the adapter sets the sweep threshold.** The sweep threshold decides how much stake a validator can hold after the migration fork. Where a bond covers a fixed amount of stake per validator, a higher threshold would raise the stake per unit of bond. A threshold of 32 ETH keeps today's sweep above 32 ETH for `0x01` validators, and 2048 ETH keeps the bond-to-stake ratio of `0x02` validators. 8192 ETH is the maximum effective balance of [EIP-8561][eip-8561].

**Why the adapter checks only that a key is deposited.** The check stops a node operator from registering for a validator whose BLS public key it uploaded as its own key without a deposit, since every validator of the staking modules has the same withdrawal address. Whether a validator has exited is left to the node operator, who pays the fee for an ignored request. So the adapter needs no exit accounting, and this LIP does not depend on [LIP-42][lip-42].

**Why each adapter can be paused.** A pause of an adapter stops the registrations of one staking module, while the other adapters keep working.

**Why only a role holder sends fork-consolidations.** A fork-consolidation moves a validator's stake into another validator at the migration fork. In a node operator's hands it would change the stake that a bond covers. The role holder chooses which keys consolidate before the migration fork, and the adapter puts no limit on that choice to stay simple (see [Fork-consolidations](#fork-consolidations)).

**Why `PQRegistrationRequestAdded` carries the proof of possession.** The migration fork changes how every validator signs. So Lido logs each request in full, as `WithdrawalVault` does for its other requests. No contract keeps the proof, which makes the event its only source besides the calldata. An interface can take the proof from the event to repeat a registration, and anyone can check every Lido registration again, for example after a fault is found in the proof check. The cost is the log data of one full request per key.

## Security Considerations

### Threat model

A registration is secure only if six assumptions hold:

- The consensus layer accepts a request only if its source address is the validator's withdrawal address ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).
- The registration contract verifies the proof of possession and records its caller as the source address.
- An adapter that holds a gateway role takes each BLS public key from the deposited keys of a staking module.
- A PQ registration adapter sends only its own sweep threshold.
- The request library sends a registration only with the field lengths of EIP-8483.
- No two deposited keys have the same BLS public key. If two did, each of the two node operators could register PQ material for the same validator.

### Who can register

The proof of possession ties the leanXMSS public key to the BLS public key and to the chain. It does not authorize the caller ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a validator of a staking module the source address is `WithdrawalVault`, so the Lido contracts authorize the caller: a PQ registration adapter accepts only the node operator's owner address and its registrant, and the fork-consolidation adapter accepts only a holder of `REGISTER_FORK_CONSOLIDATION_ROLE`.

Copying a request from the calldata does not help a third party. The consensus layer ignores a copy sent from a different source address. The registration contract rejects a copy made for a different validator, because the proof of possession covers the BLS public key.

### A stolen owner address or registrant

A thief who holds a node operator's owner address or registrant can register their own PQ material for that node operator's validators. After the migration fork, the thief signs for those validators and can get them slashed, but cannot withdraw the stake. The thief cannot change the sweep threshold or send a fork-consolidation.

If the registrant is stolen, the node operator sets a new registrant and registers again. If the owner address is stolen, the thief can do the same and the last request wins, so the node operator exits the validators. In the last blocks before the [freeze](#freeze-before-the-migration-fork) there is no time for that. After the freeze, nobody can change a Lido registration, including the thief.

### A holder of a gateway role

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration for any validator whose withdrawal address is `WithdrawalVault`, with any sweep threshold. A registration needs only a valid proof of possession for a leanXMSS key that the sender chooses. So the role controls the registration of every such validator with `0x01` or `0x02` withdrawal credentials. A contract that holds `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can send a fork-consolidation of any such validator into any other validator, including one whose withdrawal address is not `WithdrawalVault`. The gateway does not check the target, so only the fork-consolidation adapter limits the targets to deposited keys of the target staking module. Neither role has a rate limit or is limited to one staking module. The DAO grants both roles, and only to the adapters.

A wrong request is public and has no effect before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway. Neither removes a request that the consensus layer already holds: only a new request for the same validator replaces it.

### Fork-consolidations

A node operator cannot send a fork-consolidation. A PQ registration adapter reaches only `addPQRegistrationRequests`, and the registration contract rejects a registration whose PQ material starts with 32 zero bytes. The registration contract tells the two kinds of request apart by the length of the calldata. The request library checks the length of every field, so the calldata of a registration never has the length of a fork-consolidation. Otherwise a node operator could consolidate its validator into any registered validator, of any node operator or staking module, and move stake out of its bond's coverage at the migration fork.

A holder of `REGISTER_FORK_CONSOLIDATION_ROLE` can consolidate any deposited key of the source staking modules into any deposited key of the target staking module. Such a fork-consolidation replaces the validator's own registration. A wrong one makes the validator exit at the migration fork or moves its stake to another node operator's validator. A node operator can replace a fork-consolidation of its own validator by registering PQ material for it, if its staking module has a PQ registration adapter. The pauser committee can pause the fork-consolidation adapter alone.

A fork-consolidation is applied only if its target is registered for itself at the migration fork. The target stops being registered for itself when it initiates an exit, becomes the source of an EIP-7251 consolidation or gets a fork-consolidation of its own. Every validator consolidated into that target then exits at the migration fork as unregistered, unless the target or the validator is registered again before it ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]). A fork-consolidation is also not applied if it would leave its target more than 1 ETH above the maximum effective balance of 8192 ETH. Its source then exits at the migration fork as unregistered ([consensus-specs, Izar, `process_validator_pq_registrations`][izar-process-registrations]).

### The pauser committee

The pauser committee can pause the gateway and the adapters for any duration. A pause long before the planned [freeze](#freeze-before-the-migration-fork) stops all registrations, and every validator without one exits at the migration fork. Only the Aragon Agent holds `RESUME_ROLE`, so lifting such a pause takes a DAO vote, and the DAO can revoke the committee's role.

### ETH flows

`WithdrawalVault` receives all withdrawals of the staking modules' validators. Its new entry points send ETH only to the registration contract, and only the fee (see [WithdrawalVault](#withdrawalvault)).

The refund is a call to the refund recipient. It is the last thing the gateway does. The adapter does nothing after the gateway returns. So a call to an adapter from inside the refund is a separate call with all its checks.

### Unchecked VRF data

No contract checks the part of the PQ material that follows the leanXMSS public key. The proof of possession does not cover it.

### Denial of service

A third party can add its own requests to the registration contract's queue. After activation, the consensus layer processes a limited number of requests per block, so these requests delay the ones behind them. They cannot remove or change a Lido registration. The consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations.

## Failure Modes

**The consensus layer ignores a request.** The validator keeps the registration it had, or stays without one. Nothing changes for it before the migration fork, and registration monitoring reports the request. The node operator removes the cause and registers again.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later. A fork-consolidation is ignored if the consensus layer processes it before the target's own registration. The role holder sends it again.

**An adapter is paused.** The node operators of that staking module, or the role holder for the fork-consolidation adapter, cannot send requests until the pause ends. The other adapters keep working. The adapter emits `Paused`, and resuming works as for the gateway below.

**The gateway is paused before the planned freeze.** The pauser committee, or someone who controls it, pauses the gateway early. While the gateway is paused, no validator of the staking modules can register or change its registration, and a validator with no registration at the migration fork exits. The gateway emits `Paused` with the duration of the pause. The Aragon Agent holds `RESUME_ROLE`, so resuming before the pause ends takes a DAO vote. Otherwise the pause ends after its duration, unless the pauser committee pauses again.

## Known Issues

- **Validators without a registration.** How Lido handles validators whose node operators do not register is the subject of future LIPs. The [freeze before the migration fork](#freeze-before-the-migration-fork) settles the registrations themselves.
- **Staking modules without a PQ registration adapter.** Their node operators cannot register PQ material. Simple DVT validators can be consolidated into Curated Module v2 through the fork-consolidation adapter, if the DAO chooses it. The plan for these staking modules is out of scope of this LIP.
- **Accounting after a fork-consolidation.** How the staking modules account for a validator consolidated at the migration fork is the subject of future LIPs.
- **stVaults are out of scope.** A `StakingVault` is the withdrawal address of its validators, so it sends the request itself ([LIP-47][lip-47]).
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss a registration that somebody else made.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator can neither register nor set a registrant.
- **Deposits close to the migration fork.** An initial deposit still pending at the migration fork creates a validator that exits at once, and a top-up to a validator without a registration goes to a validator that exits. The sweep returns both after the validator becomes withdrawable ([consensus-specs, Izar, `compute_pending_deposits`][izar-pending-deposits] and [`apply_pending_deposit`][izar-apply-deposit]). A deposit request that names a BLS public key and is processed after the migration fork, including one from the last payload before it, is ignored, and its amount is not credited ([consensus-specs, Izar, `process_deposit_request`][izar-deposit-request]). Lido will need a deposit cutoff before that fork. It is out of scope of this LIP.
- **Lido contracts do not hold the leanXMSS public keys.** A validator's leanXMSS public key replaces its BLS public key at the migration fork. From then on, an execution layer request names the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]). So `WithdrawalVault` cannot send a withdrawal or EIP-7251 consolidation request for a validator by the BLS public key that its staking module stores. Triggerable exits ([LIP-30][lip-30]), `ConsolidationGateway` ([LIP-35][lip-35]) and top-ups will need each validator's leanXMSS public key. [LIP-49][lip-49] proposes a registry that stores them.
- **A late request is lost.** The consensus layer never processes a request that is still queued at the migration fork. This includes a request from the last execution block before it.

## Links

**Normative.** An implementation of this LIP needs these documents.

- [EIP-8483: Post-Quantum Material Registration][eip-8483] (Draft, at `f34250ba`)
- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `b157da78`)
- [sys-asm#62: registration contracts][sys-asm-main] (open pull request, at `bc5fa024`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]

**Informative.**

- [consensus-specs, `specs/izar`][cs-izar] (migration fork, unstable specification without a fork epoch, at `b157da78`)
- [EIP-8561: Raise Maximum Effective Balance to 8192 ETH][eip-8561] (Draft, at `7dcb5d6f`)
- [LIP-35: Staking Router v3][lip-35]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]
- [LIP-47: PQ Material Registration for stVaults][lip-47]
- [LIP-49: leanXMSS Key Registry][lip-49]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-7251]: https://eips.ethereum.org/EIPS/eip-7251
[eip-8483]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md
[eip-8483-abstract]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#abstract
[eip-8483-replacing]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#replacing-instead-of-dropping-existing-registrations
[eip-8483-authorization-by-source-address]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#authorization-by-source-address
[eip-8483-ignored-requests]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#ignored-requests
[eip-8483-public-pq-material]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#public-pq-material
[eip-8483-requests-queued-before-activation]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#requests-queued-before-activation
[eip-8483-system-call]: https://github.com/ethereum/EIPs/blob/f34250ba80bf6779e66a9784fde3b0782b5b5b31/EIPS/eip-8483.md#system-call
[eip-8561]: https://github.com/ethereum/EIPs/blob/7dcb5d6f9035d9b0316f1c62680096a52b712fac/EIPS/eip-8561.md
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/heze
[cs-validator-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/heze/beacon-chain.md#new-process_validator_pq_registration_request
[cs-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/heze/beacon-chain.md#validatorpqregistrationrequest
[cs-izar]: https://github.com/ethereum/consensus-specs/tree/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar
[izar-unfinalized]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-remove_unfinalized_pq_registrations
[izar-consolidation-targets]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-get_consolidation_targets
[izar-process-registrations]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-process_validator_pq_registrations
[izar-compute-validators]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-compute_validators
[izar-pending-deposits]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/fork.md#new-compute_pending_deposits
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-withdrawability-delay]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#time-parameters
[izar-apply-deposit]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#modified-apply_pending_deposit
[izar-deposit-request]: https://github.com/ethereum/consensus-specs/blob/b157da7840c539ab3bbf2ab4120c36ec7411b0aa/specs/izar/beacon-chain.md#modified-process_deposit_request
[sys-asm-main]: https://github.com/ethereum/sys-asm/blob/bc5fa024efe8aa08387923604ddd988ad457782d/src/pq_validator_registrations/main.eas

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-35]: ./lip-35.md
[lip-42]: ./lip-42.md
[lip-47]: ./lip-47.md
[lip-49]: ./lip-49.md
