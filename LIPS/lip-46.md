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

This proposal lets node operators register PQ material for their validators, with a [sweep threshold](#overview) that Lido sets for each staking module. It also lets an address that the DAO appoints register validators to be consolidated into other validators at the [migration fork](#overview).

**Scope.** This LIP changes these parts of the protocol:

- Each staking module whose node operators register gets a PQ registration adapter, a new contract that takes its node operators' registrations.
- A new fork-consolidation adapter takes fork-consolidations into the validators of one staking module.
- A new PQ registration gateway passes the adapters' requests to `WithdrawalVault`.
- `WithdrawalVault` gets two functions that send registration and fork-consolidation requests.
- The staking modules' operator interfaces get a registration flow.
- Lido gets registration monitoring, which tracks the registrations of these validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request that registers post-quantum (PQ) material for a validator. The PQ material starts with a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). A request also carries a sweep threshold. A second kind of request, the fork-consolidation, registers the validator to be consolidated into another validator at the migration fork ([EIP-8483, Abstract][eip-8483-abstract]). The consensus layer keeps one registration per validator: a later request overwrites it, and initiating an exit or becoming the source of an EIP-7251 consolidation removes it ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).

The consensus layer accepts a request only from the withdrawal address of a validator with `0x01` or `0x02` withdrawal credentials ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a validator of a Lido staking module, that address is `WithdrawalVault`, which cannot send the request today. The node operator generates the leanXMSS key and keeps its secret part. So the protocol needs a path where the node operator supplies the PQ material and `WithdrawalVault` sends the request.

The sweep threshold and fork-consolidations decide how much stake a validator holds after the migration fork, and so how much stake a node operator's bond covers. So Lido sets them, not the node operator.

A validator without a registration exits at the migration fork ([consensus-specs, Izar, `compute_validators`][izar-compute-validators]).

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
- **Sweep threshold.** The validator's maximum effective balance after the migration fork: the consensus layer sweeps the balance above it. The request carries it in ETH, as a big-endian `uint16`.
- **Fork-consolidation.** A request whose PQ material is 32 zero bytes followed by the BLS public key of a target validator. It registers the validator to be consolidated into the target at the migration fork. EIP-8483 calls it a consolidation. It is not an [EIP-7251][eip-7251] consolidation, which this LIP always names as such.
- **Deployment.** The moment the registration contract appears at its address. From then on it verifies and queues requests.
- **Activation.** The moment the fork that includes EIP-8483 goes live. From then on the consensus layer processes the queued requests.
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on the consensus layer uses the registrations and no longer processes registration requests.

A successful transaction does not mean that the consensus layer holds the registration. The consensus layer processes queued requests only from activation on. It ignores a request that fails a check and does not refund the fee ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]). The Lido contracts work the same way before and after activation (Figure 2).

![Timeline with three moments: deployment, activation and the migration fork. Before activation, requests wait in the registration contract's queue, and registration monitoring forecasts. After activation, the consensus layer processes the requests, and registration monitoring reads the beacon state and forecasts.](./assets/lip-46/activation_timeline.png)

*Figure 2. Before and after EIP-8483 activates.*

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

The adapter puts no limit on which keys consolidate into which. It does not check that the target is another validator, active and registered for itself: the consensus layer ignores a fork-consolidation that fails these checks. The role holder should send a fork-consolidation only after the consensus layer holds the target's own registration. It should not make a target the source of another fork-consolidation. It should only use a source that has activated by the migration fork: the migration fork ignores a fork-consolidation from a source that has not ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]). It should also keep each target and all its sources below the target's sweep threshold, with a margin for rewards: the migration fork moves only as much of a source's balance as fits below that threshold, and the rest waits until the source becomes withdrawable ([consensus-specs, Izar, `process_validator_pq_registrations`][izar-process-registrations]).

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

Only a holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE` can call `addPQRegistrationRequests`, and only a holder of `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can call `addPQConsolidationRequests`. The gateway does not check what a request contains. Both functions handle the fee in three steps:

1. It reads the fee for one request from `WithdrawalVault` and reverts if `msg.value` is less than that fee times the number of BLS public keys in the first array.
2. It sends all requests to `WithdrawalVault` in one call, with exactly the total fee.
3. It returns the rest of `msg.value` to the refund recipient.

While the gateway is paused, both functions revert. A pause does not touch the requests that the registration contract already holds. Apart from the pause, the gateway has no state that opens or closes registrations, and it does not limit the number of requests.

### WithdrawalVault

The registration contract records its caller as the request's source address, so `WithdrawalVault` has to call the registration contract itself. Its two new entry points follow the ones it has for withdrawal requests and EIP-7251 consolidation requests.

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

Only `PQ_REGISTRATION_GATEWAY` can call the two entry points. Each reads the fee once, reverts if `msg.value` is not exactly that fee times the number of requests, and sends the requests through the [request library](#request-library). Both have the `preservesEthBalance` modifier, so they send ETH only to the registration contract, and only the fee.

### Request library

`WithdrawalVault` sends both kinds of request through a library of internal functions.

- **Address.** `PQ_REGISTRATION_REQUEST` is `VALIDATOR_PQ_REGISTRATION_REQUEST_PREDEPLOY_ADDRESS` of [EIP-8483][eip-8483]. The EIP text at the linked commit still shows an earlier address. The current one, `0x14Ea4dB5DD0c2B6ff69d035337eCE4F26D0A8483`, comes from [sys-asm][sys-asm-test].
- **Fee.** The library reads the fee by calling the registration contract with empty calldata. The read reverts if the call fails or does not return exactly 32 bytes.
- **Lengths.** The library checks that every BLS public key, every PQ material and every proof of possession has the length that [EIP-8483][eip-8483] gives it. It also checks that the arrays of one call have the same length and are not empty.
- **Requests.** For each request, the library calls the registration contract with the fee for one request and the calldata that [EIP-8483][eip-8483] defines for its kind. If a call fails, the library reverts with the calldata of the failed request.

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

A pauser committee that the DAO sets is the only pauser of the gateway and the adapters. Before the migration fork, it pauses them with `pauseUntil` in two steps: first every PQ registration adapter, then the gateway. Between the two steps, the fork-consolidation adapter still works, and no node operator can replace a fork-consolidation. The DAO vote that ships this LIP approves how long before the migration fork each step comes. Both pauses last until after the migration fork.

Only `WithdrawalVault` can send requests for the staking modules' validators, so the gateway pause freezes their registrations. Once the consensus layer has processed the last queued Lido request and that block is finalized, a registration can change before the migration fork only by being removed, when its validator initiates an exit or becomes the source of an EIP-7251 consolidation. A registration counts at the migration fork only if it is finalized, so it must be written by the first slot of epoch `IZAR_FORK_EPOCH - 2`, or earlier if finality lags ([consensus-specs, Izar, `remove_unfinalized_pq_registrations`][izar-unfinalized]). The gateway pause must leave time for this. Lido proves the registrations after the migration fork, as [LIP-49][lip-49] specifies.

### Roles

| Role | Contract | Holder | Allows |
|---|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Gateway and every adapter | Aragon Agent | Grant and revoke the other roles |
| `PAUSE_ROLE` | Gateway and every adapter | Pauser committee | Pause the contract |
| `RESUME_ROLE` | Gateway and every adapter | Aragon Agent | Resume the contract |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | Gateway | Each PQ registration adapter | Call `addPQRegistrationRequests` |
| `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` | Gateway | The fork-consolidation adapter | Call `addPQConsolidationRequests` |
| `REGISTER_FORK_CONSOLIDATION_ROLE` | Fork-consolidation adapter | Set by the DAO | Call `registerForkConsolidations` |

### Off-chain components

The off-chain parts cover the consensus layer's checks, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP never learn whether the consensus layer accepted a request. So Lido needs registration monitoring for the validators of its staking modules.

Registration monitoring forecasts whether the consensus layer will accept each queued request ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]). After activation, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request and has not initiated an exit.

Registration monitoring reports every ignored request and every request that replaces a validator's PQ material. It should also report malformed PQ material, and any leanXMSS public key or BLS public key that appears more than once among the staking modules' validators.

For fork-consolidations, registration monitoring reports every fork-consolidation whose target is no longer registered for itself, or whose target would end up above its sweep threshold (see [Fork-consolidations](#fork-consolidations)).

#### Operator interfaces

Before an operator interface sends the call, it should run the same checks as the contracts and the consensus layer, and it should verify each proof of possession. Each registration carries a proof of possession and costs the registration contract's gas ([EIP-8483, "Gas cost before and after activation"][eip-8483-gas-cost]), so the interface splits a node operator's keys into batches that fit in a block.

#### Node operators

- The PQ material and the proof of possession are public. They appear in the calldata and in `PQRegistrationRequestAdded`, and the PQ material also appears in the registration contract's log. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- A node operator should use a leanXMSS key for one validator on one chain only. The registration contract accepts a proof of possession at any leaf of the key, and a leaf must sign only once. The consensus layer ignores a request whose leanXMSS public key is in another validator's registration.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration adapter | New contract, one for each staking module whose node operators register | Not upgradable, no proxy |
| Fork-consolidation adapter | New contract | Not upgradable, no proxy |
| PQ registration gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the two entry points and the gateway address. A new `finalizeUpgrade_vN` function raises its contract version by one | `WithdrawalsManagerProxy`, existing |

The upgrades do not change any existing storage layout. `WithdrawalVault` gets two immutable values and no new storage.

**A new adapter.** The DAO grants the old adapter's gateway role to the new adapter and revokes it from the old one. The registrants stay in the old adapter, so each owner address sets its registrant again. Adding the second source staking module later takes a new fork-consolidation adapter.

**A new gateway.** `WithdrawalVault` keeps the gateway address as an immutable value. So replacing the gateway takes a new implementation of `WithdrawalVault` and role grants for the new gateway. The adapters read the new address from `WithdrawalVault`.

**Switch-off.** The registration path stops when the DAO revokes the gateway roles from the adapters, or when the registration contract's queue is disabled. Neither needs an upgrade.

## Rationale

**Why the owner address registers, and can set a registrant.** The PQ material decides which key signs for the validator after the migration fork, so the right to register belongs to the owner address. That address can already change the node operator's other address. An owner address can be a multisig, and a node operator with many keys sends many transactions, so the owner address can hand this task to a registrant. Both addresses are then as sensitive as the validator keys (see [A stolen owner address or registrant](#a-stolen-owner-address-or-registrant)).

**Why one gateway serves all adapters, without a limit.** `WithdrawalVault` keeps its caller as an immutable address, so with a gateway a new adapter takes a role grant, not a new `WithdrawalVault` implementation. A limit would block honest registrations shortly before the migration fork. In exchange, an adapter that holds a gateway role can send a request for another staking module's validator (see [A holder of a gateway role](#a-holder-of-a-gateway-role)).

**Why an adapter, and no PQ material in the staking module.** The format of the PQ material belongs to Ethereum's specifications, so this LIP keeps it out of the staking modules' storage and out of the adapter's interface. The adapter needs only what the staking module already returns: the owner address, the keys and the number of deposited keys. So the staking modules stay as they are, and the DAO can replace an adapter without upgrading a staking module. The cost is that no Lido contract holds a validator's PQ material (see [Known Issues](#known-issues)).

**Why the adapter checks only that a key is deposited.** The check stops a node operator from registering for a validator whose BLS public key it uploaded as its own key without a deposit, since every validator of the staking modules has the same withdrawal address. An exit check would need exit accounting, and this LIP would depend on [LIP-42][lip-42].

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

If the registrant is stolen, the node operator sets a new registrant and registers again. If the owner address is stolen, the thief can do the same and the last request wins, so the node operator exits the validators. In the last blocks before the PQ registration adapters pause for the [freeze](#freeze-before-the-migration-fork), there is no time for that. After that pause, neither the node operator nor the thief can change the registration.

### A holder of a gateway role

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration for any validator whose withdrawal address is `WithdrawalVault`, with any sweep threshold. A registration needs only a valid proof of possession for a leanXMSS key that the sender chooses. So the role controls the registration of every such validator with `0x01` or `0x02` withdrawal credentials. A contract that holds `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can send a fork-consolidation of any such validator into any other validator, including one whose withdrawal address is not `WithdrawalVault`. The gateway does not check the target, so only the fork-consolidation adapter limits the targets to deposited keys of the target staking module. Neither role has a rate limit or is limited to one staking module. The DAO grants both roles, and only to the adapters.

A wrong request is public and has no effect before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway. Neither removes a request that the consensus layer already holds: only a new request for the same validator replaces it.

### Fork-consolidations

A node operator cannot send a fork-consolidation. A PQ registration adapter reaches only `addPQRegistrationRequests`, and the registration contract rejects a registration whose PQ material starts with 32 zero bytes. The registration contract tells the two kinds of request apart by the length of the calldata. The request library checks the length of every field, so the calldata of a registration never has the length of a fork-consolidation. Otherwise a node operator could consolidate its validator into any registered validator, of any node operator or staking module, and move stake out of its bond's coverage at the migration fork.

A holder of `REGISTER_FORK_CONSOLIDATION_ROLE` can consolidate any deposited key of the source staking modules into any deposited key of the target staking module. Such a fork-consolidation replaces the validator's own registration. A wrong one makes the validator exit at the migration fork or moves its stake to another node operator's validator. A node operator can replace a fork-consolidation of its own validator by registering PQ material for it, if its staking module has a PQ registration adapter. The pauser committee can pause the fork-consolidation adapter alone.

A fork-consolidation is applied only if its target is registered for itself at the migration fork. The target stops being registered for itself when it initiates an exit, becomes the source of an EIP-7251 consolidation or gets a fork-consolidation of its own. Every validator consolidated into that target then exits at the migration fork as unregistered, unless the validator registers for itself again, or the target, in the last case, registers for itself again before it ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]). A fork-consolidation is also ignored if its source has not activated by the migration fork, and the source then exits as unregistered ([consensus-specs, Izar, `get_consolidation_targets`][izar-consolidation-targets]). A fork-consolidation moves only as much of its source's balance as fits below the target's sweep threshold, which the migration fork takes from the target's own registration before it applies any fork-consolidation. The source exits at the migration fork in any case. The rest of its balance waits until the source becomes withdrawable, up to 16384 epochs (about 73 days) later ([consensus-specs, Izar, `process_validator_pq_registrations`][izar-process-registrations]).

### The pauser committee

The pauser committee can pause the gateway and the adapters for any duration. A pause long before the planned [freeze](#freeze-before-the-migration-fork) stops all registrations, and every validator without one exits at the migration fork. Only the Aragon Agent holds `RESUME_ROLE`, so lifting such a pause takes a DAO vote, and the DAO can revoke the committee's role. `pauseUntil` reverts while a contract is paused, so to extend a pause a DAO vote must first resume the contract.

### ETH flows

The refund is a call to the refund recipient. It is the last thing the gateway does. The adapter does nothing after the gateway returns. So a call to an adapter from inside the refund is a separate call with all its checks.

### Unchecked VRF data

No contract checks the part of the PQ material that follows the leanXMSS public key. The proof of possession does not cover it.

### Denial of service

A third party can add its own requests to the registration contract's queue. After activation, the consensus layer processes a limited number of requests per block, so these requests delay the ones behind them. They cannot remove or change a Lido registration. The consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations. A delay matters near the [freeze](#freeze-before-the-migration-fork): a Lido request that the consensus layer processes after the finality deadline does not count at the migration fork. So the freeze leaves a margin for the queue, and registration monitoring tracks the queue position of Lido's last requests.

## Failure Modes

**The consensus layer ignores a request.** The validator keeps the registration it had, or stays without one. Nothing changes for it before the migration fork, and registration monitoring reports the request. The node operator removes the cause and registers again.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later. A fork-consolidation is ignored if the consensus layer processes it before the target's own registration. The role holder sends it again.

**The gateway is paused before the planned freeze.** No validator of the staking modules can register or change its registration until the pause ends or a DAO vote resumes the gateway. The gateway emits `Paused` with the duration of the pause (see [The pauser committee](#the-pauser-committee)).

## Known Issues

- **Validators without a registration.** How Lido handles validators whose node operators do not register is the subject of future LIPs. The [freeze before the migration fork](#freeze-before-the-migration-fork) settles the registrations themselves.
- **Staking modules without a PQ registration adapter.** Their node operators cannot register PQ material. Simple DVT validators can be consolidated into Curated Module v2 through the fork-consolidation adapter, if the DAO chooses it. The plan for these staking modules is out of scope of this LIP.
- **Accounting after a fork-consolidation.** How the staking modules account for a validator consolidated at the migration fork is the subject of future LIPs.
- **stVaults are out of scope.** A `StakingVault` is the withdrawal address of its validators, so it sends the request itself ([LIP-47][lip-47]).
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss a registration that somebody else made.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator can neither register nor set a registrant.
- **Deposits close to the migration fork.** An initial deposit still pending at the migration fork creates a validator that exits at once, and a top-up to a validator without a registration goes to a validator that exits. The sweep returns both after the validator becomes withdrawable ([consensus-specs, Izar, `compute_pending_deposits`][izar-pending-deposits] and [`apply_pending_deposit`][izar-apply-deposit]). A deposit request that names a BLS public key and is processed after the migration fork, including one from the last payload before it, is ignored, and its amount is not credited ([consensus-specs, Izar, `process_deposit_request`][izar-deposit-request]). A validator can register only once the consensus layer has added it, so a validator added too late to register before the [freeze](#freeze-before-the-migration-fork) also exits at the migration fork. Lido will need a deposit cutoff before the freeze. It is out of scope of this LIP.
- **Lido contracts do not hold the leanXMSS public keys.** A validator's leanXMSS public key replaces its BLS public key at the migration fork. From then on, an execution layer request names the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]). So `WithdrawalVault` cannot send a withdrawal or EIP-7251 consolidation request for a validator by the BLS public key that its staking module stores. Triggerable exits ([LIP-30][lip-30]), `ConsolidationGateway` ([LIP-35][lip-35]) and top-ups will need each validator's leanXMSS public key. [LIP-49][lip-49] stores them in the staking modules.

## Links

**Normative.** An implementation of this LIP needs these documents.

- [EIP-8483: Post-Quantum Material Registration][eip-8483] (Draft, at `af606a12`)
- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `ce7e716e`)
- [sys-asm: registration contracts][sys-asm-main] (at `1fd40cfc`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]

**Informative.**

- [consensus-specs, `specs/izar`][cs-izar] (migration fork, unstable specification without a fork epoch, at `ce7e716e`)
- [EIP-8561: Raise Maximum Effective Balance to 8192 ETH][eip-8561] (Draft, at `7dcb5d6f`)
- [LIP-35: Staking Router v3][lip-35]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]
- [LIP-47: PQ Material Registration for stVaults][lip-47]
- [LIP-49: leanXMSS Keys for Staking Modules][lip-49]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-7251]: https://eips.ethereum.org/EIPS/eip-7251
[eip-8483]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md
[eip-8483-abstract]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#abstract
[eip-8483-authorization-by-source-address]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#authorization-by-source-address
[eip-8483-gas-cost]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#gas-cost-before-and-after-activation
[eip-8483-ignored-requests]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#ignored-requests
[eip-8483-public-pq-material]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#public-pq-material
[eip-8483-requests-queued-before-activation]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#requests-queued-before-activation
[eip-8483-system-call]: https://github.com/ethereum/EIPs/blob/af606a126e738da0eb7299fd5cfc139684b21181/EIPS/eip-8483.md#system-call
[eip-8561]: https://github.com/ethereum/EIPs/blob/7dcb5d6f9035d9b0316f1c62680096a52b712fac/EIPS/eip-8561.md
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/heze
[cs-validator-request]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/heze/beacon-chain.md#new-process_validator_pq_registration_request
[cs-izar]: https://github.com/ethereum/consensus-specs/tree/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar
[izar-unfinalized]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/fork.md#new-remove_unfinalized_pq_registrations
[izar-consolidation-targets]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/fork.md#new-get_consolidation_targets
[izar-process-registrations]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/fork.md#new-process_validator_pq_registrations
[izar-compute-validators]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/fork.md#new-compute_validators
[izar-pending-deposits]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/fork.md#new-compute_pending_deposits
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-apply-deposit]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/beacon-chain.md#modified-apply_pending_deposit
[izar-deposit-request]: https://github.com/ethereum/consensus-specs/blob/ce7e716e50f4337cd40038257d9517ed2bd9b950/specs/izar/beacon-chain.md#modified-process_deposit_request
[sys-asm-main]: https://github.com/ethereum/sys-asm/blob/1fd40cfc6e7bf0ce841e49556360879f1a9a96ba/src/pq_validator_registrations/main.eas
[sys-asm-test]: https://github.com/ethereum/sys-asm/blob/1fd40cfc6e7bf0ce841e49556360879f1a9a96ba/test/PQRegistration.t.sol

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-35]: ./lip-35.md
[lip-42]: ./lip-42.md
[lip-47]: ./lip-47.md
[lip-49]: ./lip-49.md
