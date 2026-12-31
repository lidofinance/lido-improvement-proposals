---
lip: 46
title: PQ Material Registration for Staking Modules
status: Proposed
author: Vladimir Gorkavenko (@vgorkavenko), Dmitry Gusakov (@dgusakov)
discussions-to: https://research.lido.fi/t/lido-core-staking-pqai-plan/12348
created: 2026-12-04
---

# LIP-46. PQ Material Registration for Staking Modules

> [!WARNING]
> **The Ethereum specifications this LIP builds on are not final yet.** [Links](#links) gives their current state and versions.

## Simple Summary

Ethereum plans to move validator signatures from BLS to post-quantum signatures. Before the move, [EIP-8483][eip-8483] lets a validator's withdrawal address register post-quantum (PQ) material for that validator. For a validator of a Lido staking module, the withdrawal address is a Lido contract. The node operator holds the validator keys but cannot send the registration.

This proposal lets node operators register PQ material for their validators, with a [sweep threshold](#overview) that Lido sets for each staking module. It also lets an address that the DAO appoints register validators to be consolidated into other validators at the [migration fork](#overview).

**Scope.** This LIP changes these parts of the protocol:

- Each staking module whose node operators register gets a PQ registration adapter, a new contract that takes its node operators' registrations.
- A new PQ consolidation adapter takes fork-consolidations between the validators of one staking module.
- A new PQ request gateway passes the adapters' requests to `WithdrawalVault`.
- `WithdrawalVault` gets two functions that send registration and fork-consolidation requests.
- The staking modules' operator interfaces get a registration flow.
- Lido gets registration monitoring, which tracks the registrations of these validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request that registers post-quantum (PQ) material for a validator. The PQ material starts with a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). A request also carries a sweep threshold. A second kind of request, the fork-consolidation, registers the validator to be consolidated into another validator at the migration fork ([EIP-8483, Abstract][eip-8483-abstract]). The consensus layer keeps one registration per validator, and a later request overwrites it ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).

The consensus layer accepts a request only from the withdrawal address of a validator with `0x01` or `0x02` withdrawal credentials ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a validator of a Lido staking module, that address is `WithdrawalVault`, which cannot send the request today. The node operator generates the leanXMSS key and keeps its secret part. So the protocol needs a path where the node operator supplies the PQ material and `WithdrawalVault` sends the request.

The sweep threshold and fork-consolidations decide how much stake a validator holds after the migration fork, and so how much stake a node operator's bond covers. So Lido sets them, not the node operator.

A validator without a registration exits at the migration fork ([consensus-specs, Izar, `initiate_legacy_validator_exits`][izar-legacy-exits]).

## Specification

### Overview

A registration passes through four contracts in one transaction (Figure 1).

![The registration paths. The owner address or the registrant calls the PQ registration adapter, and an address appointed by the DAO calls the PQ consolidation adapter. Each adapter reads the keys from its staking module, and the PQ registration adapter also reads the owner address. Each adapter calls the PQ request gateway, which calls WithdrawalVault, which calls the registration contract. Later, the consensus layer accepts or ignores each request.](./assets/lip-46/registration_paths.png)

*Figure 1. Registration paths.*

Blue: new contract. Grey: Ethereum. Solid arrows: one transaction. Dotted arrow: later, outside that transaction.

A fork-consolidation takes the same path, through the [PQ consolidation adapter](#pq-consolidation-adapter).

This LIP uses these terms:

- **Owner address.** The address that `getNodeOperatorOwner` returns for a node operator. It is the manager address if the node operator has extended manager permissions, and the reward address otherwise.
- **Registrant.** An address that the owner address sets to register PQ material in its place.
- **Registration contract.** The EIP-8483 predeploy that receives validators' requests.
- **Proof of possession.** A leanXMSS signature over the chain, the BLS public key and the leanXMSS public key. The registration contract verifies it.
- **Sweep threshold.** The validator's maximum effective balance after the migration fork: the consensus layer sweeps the balance above it. The request carries it in ETH, as a big-endian `uint16`.
- **Fork-consolidation.** A request whose PQ material is 32 zero bytes followed by the BLS public key of a target validator. It registers the validator to be consolidated into the target at the migration fork. EIP-8483 calls it a consolidation. It is not an [EIP-7251][eip-7251] consolidation, which this LIP always names as such.
- **Deployment.** The moment the registration contract appears at its address. From then on it verifies and queues requests.
- **Activation.** The moment the fork that includes EIP-8483 goes live. From then on the consensus layer processes the queued requests.
- **Registration stop.** The moment, shortly before the migration fork, when Ethereum disables the registration contract. From then on the contract rejects new requests, and a request still in its queue never reaches the consensus layer ([EIP-8588][eip-8588]).
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on the consensus layer uses the registrations.

A successful transaction does not mean that the consensus layer holds the registration. The consensus layer processes queued requests only from activation on. It ignores a request that fails a check ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]). The Lido contracts work the same way before and after activation (Figure 2).

![Timeline with three moments: deployment, activation and the registration stop. Before activation, requests wait in the registration contract's queue, and registration monitoring forecasts. After activation, the consensus layer processes the requests, and registration monitoring reads the beacon state and forecasts.](./assets/lip-46/activation_timeline.png)

*Figure 2. Before and after EIP-8483 activates.*

### PQ registration adapter

Each staking module whose node operators register gets its own PQ registration adapter. It keeps three immutable values: the address of the PQ request gateway, the staking module's address and the sweep threshold for the module's validators. It reads node operators and keys through the `BaseModule` interface ([LIP-33][lip-33]).

| Staking module | Sweep threshold | Reason |
|---|---|---|
| Community Staking Module, `0x01` withdrawal credentials | 32 ETH | Keeps today's sweep above 32 ETH |
| Community Staking Module, `0x02` withdrawal credentials | 2048 ETH | Keeps the bond-to-stake ratio |
| Curated Module v2 | 8192 ETH | Maximum effective balance of [EIP-8561][eip-8561] |

```solidity
struct PQRegistration {
    uint256 keyIndex;
    bytes pqData;
    bytes signature;
}

function registerPQMaterial(
    uint256 nodeOperatorId,
    PQRegistration[] calldata registrations
) external;

function setRegistrant(uint256 nodeOperatorId, address registrant) external;

function getRegistrant(uint256 nodeOperatorId) external view returns (address);

function SWEEP_THRESHOLD() external view returns (uint16);
```

In `PQRegistration`, `keyIndex` is the index of the key in the node operator's key list, `pqData` is the PQ material and `signature` is the proof of possession.

Only the node operator's owner address can call `setRegistrant`. The adapter stores one registrant per node operator, so the registrant keeps working when the owner address changes, until the new owner address replaces or removes it. Setting the zero address removes the registrant. The call reverts if the registrant does not change. `getRegistrant` returns the registrant, or the zero address. A change of the owner address does not undo registrations already sent, so the new owner address should first replace or remove the registrant and then register the node operator's validators again.

`registerPQMaterial` requires all of the following:

- `msg.sender` is the node operator's owner address or its registrant.
- `registrations` is not empty, and its key indices are in strictly increasing order, so no key index appears twice.
- Each key index is lower than the node operator's number of deposited keys.

The adapter does not check whether a key has exited or been withdrawn. The consensus layer ignores a request for a validator that has initiated an exit, and the caller loses the gas.

The call then does two things:

1. For each item of `registrations`, in array order, it reads the key's BLS public key from the staking module, builds a request with `SWEEP_THRESHOLD` and emits `PQRegistrationRequested`.
2. It sends the batch to the PQ request gateway in one call.

The call is atomic. If a check fails, or if the gateway or the registration contract reverts for any request, no request is sent and the caller loses only gas.

The adapter only reads from the staking module, so a registration works while the staking module is paused.

The adapter uses `PausableUntil`, with the same pause and resume functions as the gateway. While it is paused, `registerPQMaterial` reverts, and the other adapters keep working. A gateway pause stops all adapters.

### PQ consolidation adapter

The PQ consolidation adapter takes fork-consolidations from the holder of `REGISTER_PQ_CONSOLIDATION_ROLE`. It keeps two immutable values: the address of the PQ request gateway and the address of one staking module, Curated Module v2. Both the source and the target of every fork-consolidation belong to that staking module. The adapter reads the keys through the `IStakingModule` interface.

```solidity
struct PQConsolidation {
    uint256 sourceNodeOperatorId;
    uint256 sourceKeyIndex;
    uint256 targetNodeOperatorId;
    uint256 targetKeyIndex;
}

function registerPQConsolidations(
    PQConsolidation[] calldata pqConsolidations
) external;
```

Key indices are indices in the node operator's key list.

Only a holder of `REGISTER_PQ_CONSOLIDATION_ROLE` can call `registerPQConsolidations`. The call requires all of the following:

- `pqConsolidations` is not empty, and its sources are in strictly increasing order by node operator ID, then key index, so no source appears twice.
- Each source key index and each target key index is lower than its node operator's number of deposited keys.

For each item, in array order, the adapter reads both BLS public keys and emits `PQConsolidationRequested`. Several items can name the same target. It then sends the batch to the gateway in one call to `addPQConsolidationRequests`.

The adapter puts no limit on which keys consolidate into which. It does not check that the target is active and registered for itself: the consensus layer ignores a fork-consolidation that fails these checks. The role holder should send a fork-consolidation only after the consensus layer holds the target's own registration. The role holder should also check on the consensus layer that the target's withdrawal address is `WithdrawalVault`. It should not make a target the source of another fork-consolidation. It should only use a source that has activated by the migration fork, is not slashed and has not initiated an exit: the migration fork ignores a fork-consolidation from any other source. It should also keep each target and all its sources, including those of pending EIP-7251 consolidations, below the target's sweep threshold, with a margin for rewards. The migration fork applies the pending EIP-7251 consolidations first. It moves only as much of a source's balance as fits below that threshold, and the rest waits until the source becomes withdrawable ([consensus-specs, Izar, `process_consolidations`][izar-process-consolidations]).

The adapter uses `PausableUntil`, like a PQ registration adapter.

### PQ request gateway

The PQ request gateway is a new contract in Lido core. One gateway serves all adapters, and nothing else can call the two new entry points of `WithdrawalVault`. Like `TriggerableWithdrawalsGateway` ([LIP-30][lip-30]), it reads the `WithdrawalVault` address from `LidoLocator` and can be paused.

```solidity
function addPQRegistrationRequests(
    bytes[] calldata blsPubkeys,
    bytes[] calldata pqData,
    uint16[] calldata sweepThresholds,
    bytes[] calldata signatures
) external;

function addPQConsolidationRequests(
    bytes[] calldata sourceBLSPubkeys,
    bytes[] calldata targetBLSPubkeys
) external;

function shutdown() external;

function isShutdown() external view returns (bool);
```

Only a holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE` can call `addPQRegistrationRequests`, and only a holder of `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can call `addPQConsolidationRequests`. The gateway does not check what a request contains. Both functions send all requests to `WithdrawalVault` in one call.

While the gateway is paused or shut down, both functions revert. A pause does not touch the requests that the registration contract already holds. Apart from the pause and the shutdown, the gateway has no state that opens or closes registrations, and it does not limit the number of requests.

Only a holder of `SHUTDOWN_ROLE` can call `shutdown`. A shutdown is permanent: a resume does not undo it.

### WithdrawalVault

The registration contract records its caller as the request's source address, so `WithdrawalVault` has to call the registration contract itself. Its two new entry points follow the ones it has for withdrawal requests and EIP-7251 consolidation requests.

```solidity
address public immutable PQ_REQUEST_GATEWAY;
address public immutable PQ_REGISTRATION_REQUEST_SETTER;

function addPQRegistrationRequests(
    bytes[] calldata blsPubkeys,
    bytes[] calldata pqData,
    uint16[] calldata sweepThresholds,
    bytes[] calldata signatures
) external;

function addPQConsolidationRequests(
    bytes[] calldata sourceBLSPubkeys,
    bytes[] calldata targetBLSPubkeys
) external;

function setPQRegistrationRequest(address pqRegistrationRequest) external;

function getPQRegistrationRequest() external view returns (address);
```

Only `PQ_REQUEST_GATEWAY` can call the two entry points.

Only `PQ_REGISTRATION_REQUEST_SETTER`, the Curated Module Committee, can call `setPQRegistrationRequest`, and only once. The call rejects the zero address. It does not check that the address has code or that it is the address in EIP-8483.

### Sending requests

`WithdrawalVault` sends both kinds of request. The code is in its base contract `WithdrawalVaultEIP7685`, next to the EIP-7002 and EIP-7251 requests.

- **Address.** The setter sets the registration contract's address once, to `VALIDATOR_PQ_REGISTRATION_REQUEST_PREDEPLOY_ADDRESS` of [EIP-8483][eip-8483].
- **Lengths.** `WithdrawalVault` checks that every BLS public key, every PQ material and every proof of possession has the length that [EIP-8483][eip-8483] gives it. It also checks that the arrays of one call have the same length and are not empty.
- **Values.** `WithdrawalVault` reverts if a sweep threshold is below 32 ETH or above 8192 ETH, because the migration fork ignores such a threshold. It also reverts if the source and the target of a fork-consolidation are the same key. The registration contract checks neither.
- **Requests.** `WithdrawalVault` reverts if the registration contract has no code at its address, because a call to such an address would succeed. For each request, it calls the registration contract without value, with the calldata that [EIP-8483][eip-8483] defines for its kind. If a call fails, it reverts with the calldata of the failed request.

So a call of either kind reverts until the registration contract's address is set and the contract is deployed. It also reverts from the registration stop on, because the registration contract's queue is then disabled ([EIP-8483, "System call"][eip-8483-system-call] and [EIP-8588][eip-8588]).

### Events

A request produces two events, one from the adapter and one from `WithdrawalVault`: `PQRegistrationRequested` and `PQRegistrationRequestAdded` for a registration, `PQConsolidationRequested` and `PQConsolidationRequestAdded` for a fork-consolidation. Within one call, both follow the order of the adapter's input array, so a reader can match them. The gateway emits no event for a request.

**PQ registration adapter**

```solidity
event PQRegistrationRequested(uint256 indexed nodeOperatorId, uint256 keyIndex);

event RegistrantSet(uint256 indexed nodeOperatorId, address registrant);
```

**PQ consolidation adapter**

```solidity
event PQConsolidationRequested(
    uint256 indexed sourceNodeOperatorId,
    uint256 sourceKeyIndex,
    uint256 indexed targetNodeOperatorId,
    uint256 targetKeyIndex
);
```

**PQ request gateway**

```solidity
event Shutdown();
```

**`WithdrawalVault`**

```solidity
event PQRegistrationRequestAdded(bytes request);

event PQConsolidationRequestAdded(bytes request);

event PQRegistrationRequestSet(address pqRegistrationRequest);
```

`PQRegistrationRequestSet` is emitted once, when the setter sets the registration contract's address. In the other two events, `request` is the exact calldata sent to the registration contract. It starts with the BLS public key of the validator, or of the source of a fork-consolidation.

The gateway and every adapter also emit `Paused(uint256 duration)` and `Resumed()`.

### Freeze before the migration fork

Before the registration stop, the pauser committee that the DAO sets pauses the contracts with `pauseUntil` in two steps: first every PQ registration adapter, then the gateway. Between the two steps, the PQ consolidation adapter still works, and no node operator can replace a fork-consolidation. The dates of both steps are set once the registration stop has a date. Both pauses last until after the migration fork.

Only `WithdrawalVault` can send requests for the staking modules' validators, so the gateway pause freezes their registrations. Once the consensus layer has processed the last queued Lido request and that block is finalized, their registrations cannot change before the migration fork. A registration counts at the migration fork only if it is finalized ([consensus-specs, Izar, `upgrade_validators_to_izar`][izar-upgrade-validators]). A later request replaces even a finalized registration, so a validator whose last processed request is not finalized in time counts as unregistered. So the gateway pause must leave time for the queued requests: the consensus layer has to process them before the registration stop, and finalize them before the migration fork. Lido proves the registrations after the migration fork, as [LIP-49][lip-49] specifies.

### Roles

| Role | Contract | Holder | Allows |
|---|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Gateway and every adapter | Aragon Agent | Grant and revoke the other roles |
| `PAUSE_ROLE` | Gateway and every adapter | Pauser committee (Curated Module Committee) | Pause the contract |
| `RESUME_ROLE` | Gateway and every adapter | Pauser committee (Curated Module Committee) | Resume the contract |
| `SHUTDOWN_ROLE` | Gateway | CircuitBreaker Committee (`0x8772E3a2D86B9347A2688f9bc1808A6d8917760C`) | Call `shutdown` |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | Gateway | Each PQ registration adapter | Call `addPQRegistrationRequests` |
| `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` | Gateway | The PQ consolidation adapter | Call `addPQConsolidationRequests` |
| `REGISTER_PQ_CONSOLIDATION_ROLE` | PQ consolidation adapter | Curated Module Committee | Call `registerPQConsolidations` |

### Off-chain components

The off-chain parts cover the consensus layer's checks, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP never learn whether the consensus layer accepted a request. So Lido needs registration monitoring for the validators of its staking modules.

Registration monitoring forecasts whether the consensus layer will accept each queued request ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]). After activation, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request and has not initiated an exit.

Registration monitoring reports every ignored request and every request that replaces a validator's PQ material. It should also report malformed PQ material, and any leanXMSS public key or BLS public key that appears more than once among the staking modules' validators.

For fork-consolidations, registration monitoring reports every fork-consolidation whose target is no longer registered for itself or has initiated an exit, whose target's withdrawal address is not `WithdrawalVault`, or whose target would end up above its sweep threshold (see [Fork-consolidations](#fork-consolidations)).

#### Operator interfaces

Before an operator interface sends the call, it should run the same checks as the contracts and the consensus layer, and it should verify each proof of possession. Each registration carries a proof of possession and costs the registration contract's gas ([EIP-8483, "Gas cost before and after activation"][eip-8483-gas-cost]), so the interface splits a node operator's keys into batches that fit in a transaction.

#### Node operators

- The PQ material and the proof of possession are public. They appear in the calldata and in `PQRegistrationRequestAdded`, and the PQ material also appears in the registration contract's log. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- A node operator should use a leanXMSS key for one validator on one chain only. The registration contract accepts a proof of possession at any leaf of the key, and a leaf must sign only once. The consensus layer ignores a request whose leanXMSS public key is in another validator's registration. To rebuild a transaction, reuse the original proof of possession or sign at an unused leaf.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration adapter | New contract, one for each staking module whose node operators register | Not upgradable, no proxy |
| PQ consolidation adapter | New contract | Not upgradable, no proxy |
| PQ request gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the two entry points, the gateway address, and the setter of the registration contract's address. A new `finalizeUpgrade_v4` function raises its contract version from 3 to 4 | `WithdrawalsManagerProxy`, existing |

The upgrades do not change any existing storage layout. `WithdrawalVault` gets two immutable values and one storage slot for the registration contract's address.

**A new adapter.** The DAO grants the old adapter's gateway role to the new adapter and revokes it from the old one. The registrants stay in the old adapter, so each owner address sets its registrant again. A new contract starts unpaused, so a replacement during the freeze must be paused in the same vote.

**A new gateway.** `WithdrawalVault` and the adapters keep the gateway address as an immutable value. So replacing the gateway takes a new implementation of `WithdrawalVault`, new adapters and role grants for the new gateway. The registrants stay in the old adapters, so each owner address sets its registrant again. A new contract starts unpaused, so a replacement during the freeze must be paused in the same vote.

**A new registration contract.** `WithdrawalVault` keeps the field lengths and the sweep threshold range in its bytecode, and the registration contract's address cannot change once set. So if the registration contract or the leanXMSS verifier changes after the address is set, or if a change affects these values, the DAO has to upgrade `WithdrawalVault`. The gateway, the adapters and the registrants stay, unless the gateway was shut down.

**Switch-off.** The registration path stops when the DAO revokes the gateway roles from the adapters, when the gateway is shut down, or when the registration contract's queue is disabled. None needs an upgrade.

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
- `WithdrawalVault` sends a registration only with the field lengths of EIP-8483.
- No two deposited keys have the same BLS public key. If two did, each of the two node operators could register PQ material for the same validator.

### Who can register

The proof of possession ties the leanXMSS public key to the BLS public key and to the chain. It does not authorize the caller ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a validator of a staking module the source address is `WithdrawalVault`, so the Lido contracts authorize the caller: a PQ registration adapter accepts only the node operator's owner address and its registrant, and the PQ consolidation adapter accepts only a holder of `REGISTER_PQ_CONSOLIDATION_ROLE`.

Copying a request from the calldata does not help a third party. The consensus layer ignores a copy sent from a different source address. The registration contract rejects a copy made for a different validator, because the proof of possession covers the BLS public key.

### A stolen owner address or registrant

A thief who holds a node operator's owner address or registrant can register their own PQ material for that node operator's validators. After the migration fork, the thief signs for those validators and can get them slashed, but cannot withdraw the stake. The thief cannot change the sweep threshold or send a fork-consolidation. A holder of a staking module's `OPERATOR_ADDRESSES_ADMIN_ROLE` can change an owner address, and so can take over registering too.

If the registrant is stolen, the node operator sets a new registrant and registers again. If the owner address is stolen, the thief can do the same and the last request wins, so the node operator exits the validators. An exit does not remove the thief's registration, and the consensus layer ignores a new request for an exiting validator. So the thief can still get a validator slashed if it is not withdrawable by the migration fork. In the last blocks before the PQ registration adapters pause for the [freeze](#freeze-before-the-migration-fork), there is no time for that. After that pause, neither the node operator nor the thief can change the registration.

### A holder of a gateway role

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration for any validator whose withdrawal address is `WithdrawalVault`, with any sweep threshold from 32 to 8192 ETH. A registration needs only a valid proof of possession for a leanXMSS key that the sender chooses. So the role controls the registration of every such validator with `0x01` or `0x02` withdrawal credentials. A contract that holds `ADD_PQ_CONSOLIDATION_REQUEST_ROLE` can send a fork-consolidation of any such validator into any other validator, including one whose withdrawal address is not `WithdrawalVault`. The gateway does not check the target, so only the PQ consolidation adapter limits the targets to deposited keys of its staking module. Neither role has a rate limit or is limited to one staking module. At deployment, only the adapters get these roles. After that, only the DAO can grant or revoke them.

A wrong request is public and changes neither signing authority nor stake before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway. Neither removes a request that the consensus layer already holds: only a new request for the same validator replaces it.

### Fork-consolidations

A node operator cannot send a fork-consolidation. A PQ registration adapter reaches only `addPQRegistrationRequests`, and the registration contract rejects a registration whose PQ material starts with 32 zero bytes. The registration contract tells the two kinds of request apart by the length of the calldata. `WithdrawalVault` checks the length of every field, so the calldata of a registration never has the length of a fork-consolidation. Otherwise a node operator could consolidate its validator into any registered validator, of any node operator or staking module, and move stake out of its bond's coverage at the migration fork.

A holder of `REGISTER_PQ_CONSOLIDATION_ROLE` can consolidate any deposited key of the adapter's staking module into any other deposited key of that staking module. Such a fork-consolidation replaces the validator's own registration. A wrong one makes the validator exit at the migration fork or moves its stake to another node operator's validator. A node operator can replace a fork-consolidation of its own validator by registering PQ material for it, if its staking module has a PQ registration adapter and neither that adapter nor the gateway is paused. The pauser committee can pause the PQ consolidation adapter alone.

A fork-consolidation is applied only if its target is registered for itself at the migration fork and has not initiated an exit. The target fails this check when it initiates an exit, becomes the source of an EIP-7251 consolidation or gets a fork-consolidation of its own. Every validator consolidated into that target then exits at the migration fork as unregistered, unless, before the migration fork, the validator registers for itself again, the role holder consolidates it into another target, or the target, in the last case, registers for itself again. A fork-consolidation is also ignored if its source has not activated by the migration fork, is slashed or has initiated an exit, and the source then counts as unregistered ([consensus-specs, Izar, `process_consolidations`][izar-process-consolidations]). A fork-consolidation moves only as much of its source's balance as fits below the target's sweep threshold, which the migration fork takes from the target's own registration before it applies any fork-consolidation. The source exits at the migration fork in any case. The rest of its balance waits until the source becomes withdrawable, `UNREGISTERED_VALIDATOR_WITHDRAWABILITY_DELAY` (2048 epochs, about 9 days) later ([consensus-specs, Izar, `initiate_legacy_validator_exits`][izar-legacy-exits]).

### The pauser committee

The pauser committee holds `PAUSE_ROLE` directly, because the freeze needs an exact date and length and must be repeated if the registration stop or the migration fork is postponed. So it can pause the gateway and the adapters for any duration and more than once. A pause long before the planned [freeze](#freeze-before-the-migration-fork) stops all registrations, and every validator without one exits at the migration fork. The committee also holds `RESUME_ROLE`, so it can lift the pause, and a DAO vote can revoke both roles. `pauseUntil` reverts while a contract is paused, so to extend a pause the committee must first resume the contract. For emergencies, the CircuitBreaker Committee, a different multisig, can shut the gateway down. It calls the gateway directly, not through `CircuitBreaker` ([LIP-34][lip-34]).

The Curated Module Committee is the pauser committee. It also holds `REGISTER_PQ_CONSOLIDATION_ROLE` and sets the registration contract's address. So one multisig can pause the PQ registration adapters and then send fork-consolidations that node operators cannot replace. If the committee is compromised shortly before the registration stop, it can move stake between node operators of its staking module or make validators exit at the migration fork. The CircuitBreaker Committee can stop further requests with a shutdown, but a shutdown does not undo requests already sent.

### Unchecked VRF data

No contract checks the part of the PQ material that follows the leanXMSS public key. The proof of possession does not cover it.

### Denial of service

A third party can add its own requests to the registration contract's queue. After activation, the consensus layer processes a limited number of requests per block, so these requests delay the ones behind them. They cannot remove or change a Lido registration. The consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations. A delay matters near the [freeze](#freeze-before-the-migration-fork): a Lido request that is still queued at the registration stop is lost, and one that is not finalized in time does not count at the migration fork. So the freeze leaves a margin for the queue, and registration monitoring tracks the queue position of Lido's last requests.

## Failure Modes

**The consensus layer ignores a request.** The validator keeps the registration it had, or stays without one. Nothing changes for it before the migration fork, and registration monitoring reports the request. The node operator removes the cause and registers again.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later. A fork-consolidation is ignored if the consensus layer processes it before the target's own registration. The role holder sends it again.

**The registration contract changes after the DAO vote.** The DAO votes on this LIP before the registration contract is final, so the setter sets its address only once that contract is deployed and final. A redeployment before that, with the same interface and behaviour, changes nothing for the contracts in this LIP. If the new contract keeps the interface but handles a request differently, the requests that `WithdrawalVault` builds would have another effect, and no contract in this LIP can detect that. The CircuitBreaker Committee then shuts the gateway down. It can do so before the new contract is deployed and before the address is set, so that neither a mistake nor a compromise of the setter can connect the contracts in this LIP to it. After the shutdown, no registration and no fork-consolidation can be sent until a DAO vote installs contracts that match the new registration contract (see [Upgradability](#upgradability)).

**The setter sets a wrong address.** The address cannot change once set, so only a DAO vote that upgrades `WithdrawalVault` can fix it. If the address has no code, every request reverts. If it has the code of another contract, a request can succeed without reaching the registration contract, and the events look the same. So before the call, the setter should check the address against the final version of [EIP-8483][eip-8483], and check that the code at that address is the final registration contract.

## Known Issues

- **Validators without a registration.** How Lido handles validators whose node operators do not register is the subject of future LIPs. The [freeze before the migration fork](#freeze-before-the-migration-fork) settles the registrations themselves.
- **Staking modules without a PQ registration adapter.** Their node operators cannot register PQ material, and the PQ consolidation adapter does not take their validators. The plan for these staking modules is out of scope of this LIP.
- **Accounting after a fork-consolidation.** How the staking modules account for a validator consolidated at the migration fork is the subject of future LIPs.
- **stVaults are out of scope.** A `StakingVault` is the withdrawal address of its validators, so it sends the request itself ([LIP-47][lip-47]).
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss a registration that somebody else made.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator can neither register nor set a registrant.
- **Deposits close to the migration fork.** The migration fork refunds every deposit that is still pending. An initial deposit creates no validator, and a top-up does not reach its validator, even a registered one ([consensus-specs, Izar, `process_legacy_deposits`][izar-legacy-deposits]). A deposit sent through the current deposit contract and processed after the migration fork is refunded too ([consensus-specs, Izar, `apply_parent_execution_payload`][izar-parent-payload]). For Lido's deposits, the refund goes to `WithdrawalVault`. A validator can register only once the consensus layer has added it, so a validator added too late to register before the [freeze](#freeze-before-the-migration-fork) also exits at the migration fork. Lido will need a deposit cutoff before the freeze. It is out of scope of this LIP.
- **Lido contracts do not hold the leanXMSS public keys.** A validator's leanXMSS public key replaces its BLS public key at the migration fork. From then on, an execution layer request names the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs, Izar, `is_legacy_pubkey`][izar-legacy-pubkey]). So `WithdrawalVault` cannot send a withdrawal or EIP-7251 consolidation request for a validator by the BLS public key that its staking module stores. Triggerable exits ([LIP-30][lip-30]), `ConsolidationGateway` ([LIP-35][lip-35]) and top-ups will need each validator's leanXMSS public key. [LIP-49][lip-49] stores them in the staking modules. It is planned to ship after the migration fork. Until it does, Lido cannot exit or consolidate validators. Node operators cannot exit them either, because the migration fork removes voluntary exits ([consensus-specs, Izar, `process_operations`][izar-process-operations]).

## Links

**Normative.** An implementation of this LIP needs these documents.

- [EIP-8483: Post-Quantum Material Registration][eip-8483] (Draft, at `f47b12ce`)
- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `fcc2faa4`)
- [sys-asm: registration contracts][sys-asm-main] (at `6eedcea1`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]

**Informative.**

- [consensus-specs, `specs/izar`][cs-izar] (migration fork, unstable specification without a fork epoch, at `fcc2faa4`)
- [EIP-8561: Raise Maximum Effective Balance to 8192 ETH][eip-8561] (Draft, at `7dcb5d6f`)
- [EIP-8588: Disable Post-Quantum Material Registration][eip-8588] (Draft, at `61e1cfdc`)
- [LIP-35: Staking Router v3][lip-35]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]
- [LIP-47: PQ Material Registration for stVaults][lip-47]
- [LIP-49: leanXMSS Keys for Staking Modules][lip-49]

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- Pinned versions of the sources. A new version of a source changes only the hashes in this block and in Links. -->

[eip-7251]: https://eips.ethereum.org/EIPS/eip-7251
[eip-8483]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md
[eip-8483-abstract]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#abstract
[eip-8483-authorization-by-source-address]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#authorization-by-source-address
[eip-8483-gas-cost]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#gas-cost-before-and-after-activation
[eip-8483-ignored-requests]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#ignored-requests
[eip-8483-public-pq-material]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#public-pq-material
[eip-8483-requests-queued-before-activation]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#requests-queued-before-activation
[eip-8483-system-call]: https://github.com/ethereum/EIPs/blob/f47b12ce76f518c65223aa782e7defa3f8bf5e9e/EIPS/eip-8483.md#system-call
[eip-8561]: https://github.com/ethereum/EIPs/blob/7dcb5d6f9035d9b0316f1c62680096a52b712fac/EIPS/eip-8561.md
[eip-8588]: https://github.com/ethereum/EIPs/blob/61e1cfdca08dbe8e153f0faa9e1955c13dd15be9/EIPS/eip-8588.md
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/heze
[cs-validator-request]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/heze/beacon-chain.md#new-process_validator_pq_registration_request
[cs-izar]: https://github.com/ethereum/consensus-specs/tree/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar
[izar-upgrade-validators]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/fork.md#new-upgrade_validators_to_izar
[izar-process-consolidations]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/fork.md#new-process_consolidations
[izar-legacy-exits]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/fork.md#new-initiate_legacy_validator_exits
[izar-legacy-deposits]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/fork.md#new-process_legacy_deposits
[izar-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/beacon-chain.md#new-is_legacy_pubkey
[izar-process-operations]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/beacon-chain.md#modified-process_operations
[izar-parent-payload]: https://github.com/ethereum/consensus-specs/blob/fcc2faa420e03a279afd49b439e8cc03d510c324/specs/izar/beacon-chain.md#modified-apply_parent_execution_payload
[sys-asm-main]: https://github.com/ethereum/sys-asm/blob/6eedcea154707b6e8405cd4eb0863e3fe9f7f1ba/src/pq_validator_registrations/main.eas

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-34]: ./lip-34.md
[lip-35]: ./lip-35.md
[lip-42]: ./lip-42.md
[lip-47]: ./lip-47.md
[lip-49]: ./lip-49.md
