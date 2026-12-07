---
lip: 46
title: PQ Material Registration for Lido Staking Modules
status: WIP
author: Vladimir Gorkavenko (@vgorkavenko)
discussions-to: TBD
created: 2026-12-04
---

# LIP-46. PQ Material Registration for Lido Staking Modules

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications it builds on is final yet. [Links](#links) gives their current state and versions.

## Simple Summary

Ethereum plans to move validator signatures from BLS to post-quantum signatures. Before the move, [EIP-8483][eip-8483] lets a validator's withdrawal address register post-quantum (PQ) material for that validator. For a validator of a Lido staking module, the withdrawal address is a Lido contract. The node operator holds the validator keys but cannot send the registration.

This proposal lets node operators register PQ material for their validators. Only validators with compounding (`0x02`) withdrawal credentials can register.

**Scope.** This LIP changes these parts of the protocol:

- Each staking module with `0x02` withdrawal credentials gets a PQ registration adapter, a new contract that takes its node operators' registrations.
- A new PQ registration gateway passes the adapters' requests to `WithdrawalVault`.
- `WithdrawalVault` gets a function that sends registration requests.
- The staking modules' interface gets a registration flow.
- Lido gets registration monitoring, which tracks the registrations of these validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request that lets a validator's withdrawal address (the execution address in its withdrawal credentials) commit 64 bytes of PQ material for that validator. The first 32 bytes are a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). EIP-8483 gives the other 32 bytes no meaning, but says they are intended for verifiable random function (VRF) data. The consensus layer keeps one entry of PQ material per validator, and a later request overwrites it. It also removes the entry when the validator initiates an exit or becomes the source of a consolidation. How the PQ material is used is left to a later fork, which EIP-8483 calls the migration fork ([EIP-8483, Abstract][eip-8483-abstract] and ["Replacing instead of dropping existing registrations"][eip-8483-replacing]).

The consensus layer authorizes a registration by where it comes from: it accepts a request only if the source address is the validator's withdrawal address ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). There are four more conditions: the consensus layer knows the validator, the validator has compounding (`0x02`) withdrawal credentials, it has not initiated an exit, and no current registration holds the same leanXMSS public key ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).

For a validator of a Lido staking module, the withdrawal address is `WithdrawalVault`. It cannot send an EIP-8483 request today, so no such validator can register PQ material, whatever its node operator does.

The node operator chooses the PQ material: it generates the leanXMSS key, keeps the secret part, and signs with that key after the migration fork. Lido contracts hold no validator keys. So the protocol needs a path where the node operator supplies the PQ material and the withdrawal address sends the request.

A validator without a registration cannot stay active after the migration fork. It gets a derived key that nobody can sign with, exits at the migration fork and becomes withdrawable at most 2^14 epochs later ([consensus-specs `pq` branch, `fork.md`, Introduction][pq-fork-introduction] and [`UNREGISTERED_VALIDATOR_WITHDRAWABILITY_DELAY`][pq-withdrawability-delay]).

## Specification

### Overview

A registration passes through four contracts in one transaction (Figure 1).

![The registration path. The owner address or the registrant calls the PQ registration adapter. The adapter reads the owner address and the keys from the staking module and calls the PQ registration gateway, which calls WithdrawalVault, which calls the registration contract. Later, the consensus layer accepts or ignores each request.](./assets/lip-46/registration_paths.png)

*Figure 1. Registration path.*

Blue: new contract. Grey: Ethereum. Solid arrows: one transaction. Dotted arrow: later, outside that transaction.

This LIP uses these terms:

- **Owner address.** The address that `getNodeOperatorOwner` returns for a node operator. It is the manager address if the node operator has extended manager permissions, and the reward address otherwise.
- **Registrant.** An address that the owner address sets to register PQ material in its place.
- **Registration contract.** The EIP-8483 predeploy that receives validators' requests.
- **Proof of possession.** A leanXMSS signature over the chain, the BLS public key and the leanXMSS public key. The registration contract verifies it.
- **Deployment.** The moment the registration contract appears at its address. From then on it verifies and queues requests. Before that, a registration call reverts.
- **Activation.** The moment the fork that includes EIP-8483 goes live. From then on the consensus layer processes the queued requests, and the fee depends on demand.
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on the consensus layer uses the registered PQ material and no longer processes registration requests.

The caller sends the PQ material and a proof of possession for each key, together with ETH for the registration contract's fee.

A successful transaction does not mean that the consensus layer holds the registration. The consensus layer starts to process queued requests only at activation. It checks each request when it processes it, ignores a request that fails a check, and does not refund the fee ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]).

![Timeline with three moments: deployment, activation and the migration fork. Before activation, requests wait in the registration contract's queue, the fee is fixed, and registration monitoring forecasts. After activation, the consensus layer processes the requests, the fee depends on demand, and registration monitoring reads the beacon state and forecasts.](./assets/lip-46/activation_timeline.png)

*Figure 2. Before and after EIP-8483 activates.*

The Lido contracts in this LIP work the same way in both periods of Figure 2. When EIP-8483 activates, only the fee changes and the consensus layer starts to process the requests.

Before activation, the registration contract charges a fixed fee. After activation, the fee rises when a block holds more requests than a target number, even within that block, and falls when later blocks hold fewer ([sys-asm#60, `main.eas`][sys-asm-main]).

A registration has no effect on the validator until the migration fork.

### PQ registration adapter

Each staking module with `0x02` withdrawal credentials gets its own PQ registration adapter. It keeps the staking module's address as an immutable value and reads node operators and keys through the `BaseModule` interface ([LIP-33][lip-33]). It reads the exit status of each key with `getKeyExitStatus`, which comes with the proof-based exit accounting of [LIP-42][lip-42]. It reads the gateway's address from `WithdrawalVault`, which it finds through `LidoLocator`. The DAO grants `ADD_PQ_REGISTRATION_REQUEST_ROLE` only to adapters of staking modules with `0x02` withdrawal credentials.

```solidity
struct PQMaterial {
    bytes32 xmssPubkey;   // first 32 bytes of the PQ material: the leanXMSS public key
    bytes32 vrfData;      // other 32 bytes; EIP-8483 names VRF data as their intended use
}

struct PQRegistration {
    uint256 keyIndex;     // index of the key in the key list of the node operator
    PQMaterial pqMaterial;
    bytes proof;          // leanXMSS proof of possession, 1,556 bytes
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
```

Only the node operator's owner address can call `setRegistrant`. The adapter stores the registrant per node operator and owner address, so a registrant stops working when the owner address changes.

`registerPQMaterial` requires all of the following:

- `msg.sender` is the node operator's owner address or its registrant.
- `registrations` is not empty and contains no key index twice.
- Each key index refers to a deposited key whose `getKeyExitStatus` is `NONE`, that is, the staking module has not recorded it as exited or withdrawn.

The call then does two things:

1. For each item of `registrations`, in array order, it reads the key's BLS public key from the staking module, builds a request and emits `PQRegistrationRequested`.
2. It sends the batch to the PQ registration gateway in one call, with all of `msg.value`. The refund goes to `refundRecipient`, or to `msg.sender` if `refundRecipient` is the zero address.

The call is atomic. If a check fails, or if the gateway or the registration contract reverts for any request, no request is sent and the caller loses only gas.

The adapter only reads from the staking module, so a registration works while the staking module is paused.

The adapter has no pause and no roles: a gateway pause stops all adapters.

### PQ registration gateway

The PQ registration gateway is a new contract in Lido core. One gateway serves all adapters, and nothing else can call the registration entry point of `WithdrawalVault`. It handles the fee, reads addresses and pauses the same way `TriggerableWithdrawalsGateway` does ([LIP-30][lip-30]).

```solidity
/// @notice Sends PQ registration requests to the registration contract
///         through `WithdrawalVault`.
/// @param pubkeys BLS public keys, 48 bytes each
/// @param pqData PQ material, 64 bytes each
/// @param proofs Proofs of possession, 1,556 bytes each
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
/// @param proofs Proofs of possession, 1,556 bytes each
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

`WithdrawalVault` sends registration requests through a library of internal functions. It checks its caller and the total fee before it calls the library.

- **Address.** The library keeps the registration contract's address as a constant. EIP-8483 has not assigned the address yet.
- **Fee.** The library reads the fee by calling the registration contract with empty calldata. The read reverts if the call fails or does not return exactly 32 bytes.
- **Lengths.** The library checks that every BLS public key is 48 bytes, every PQ material is 64 bytes and every proof of possession is 1,556 bytes. It also checks that the three arrays have the same length and are not empty.
- **Requests.** `WithdrawalVault` passes the fee for one request. For each request, the library calls the registration contract with that fee. The calldata is the BLS public key, the PQ material and the proof of possession, in this order. If a call fails, the library reverts with the calldata of the failed request.

A registration call reverts as long as the registration contract has no code at its address, because the fee read fails. It also reverts while the registration contract's queue is disabled, a state that EIP-8483 reserves for the migration fork ([EIP-8483, "System call"][eip-8483-system-call]).

If the fee rises inside a batch, the whole call reverts (see [Failure Modes](#failure-modes)).

### Events

A registration produces two events for each key: `PQRegistrationRequested` from the adapter and `PQRegistrationRequestAdded` from `WithdrawalVault`. Within one call, both follow the order of `registrations`, so a reader can match them. The gateway emits no event for a request.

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

**`WithdrawalVault`**

```solidity
/// @notice Emitted by the request library for each request
///         that it sends to the registration contract.
/// @param pubkey BLS public key of the validator (indexed: the topic is its hash)
/// @param request Exact calldata for the registration contract: the BLS public key,
///        the PQ material and the proof of possession, 1,668 bytes in total
event PQRegistrationRequestAdded(bytes indexed pubkey, bytes request);
```

The event is in the ABI of `WithdrawalVault`.

### CircuitBreaker

The DAO registers the gateway in `CircuitBreaker` ([LIP-34][lip-34]) with the same pauser committee as `TriggerableWithdrawalsGateway`.

### Roles of the PQ registration gateway

The pause and resume roles have the same holders as those of `TriggerableWithdrawalsGateway` ([LIP-30][lip-30], [LIP-34][lip-34]).

| Role | Holder | Allows |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Aragon Agent | Grant and revoke the other roles |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | Each PQ registration adapter | Call `addPQRegistrationRequests` |
| `PAUSE_ROLE` | `CircuitBreaker`, Reseal Manager of Dual Governance | Pause the gateway |
| `RESUME_ROLE` | Reseal Manager of Dual Governance | Resume the gateway |

### Off-chain components

The off-chain parts cover the consensus layer's checks, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP never learn whether the consensus layer accepted a request. So Lido needs registration monitoring for the validators of its staking modules.

Registration monitoring forecasts whether the consensus layer will accept each queued request ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]). After activation, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request and has not initiated an exit.

Registration monitoring reports every ignored request and every request that replaces a validator's PQ material. It should also report malformed PQ material, and any leanXMSS public key or BLS public key that appears more than once among the staking modules' validators.

#### Operator interfaces

The staking modules' interface gets a registration flow.

Before the interface sends the call, it should run the same checks as the contracts and the consensus layer, and it should verify each proof of possession.

#### Node operators

- The PQ material and the proof of possession are public. They appear in the calldata and in `PQRegistrationRequestAdded`, and the PQ material also appears in the registration contract's log. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- A node operator should send more ETH than the expected total fee, because the fee can change before the transaction is included. Whatever is left goes back to the refund recipient.
- A node operator should use a leanXMSS key for one validator on one chain only. Every proof of possession is signed with the same leaf of the key, and a leaf must sign only once.
- To replace a validator's PQ material, the node operator registers again with a new leanXMSS key. The consensus layer ignores a request whose leanXMSS public key is already in a registration, including the same validator's own registration.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration adapter | New contract, one for each staking module with `0x02` withdrawal credentials | Not upgradable, no proxy |
| PQ registration gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the entry point and the gateway address. A new `finalizeUpgrade_vN` function raises its contract version by one | `WithdrawalsManagerProxy`, existing |

The upgrades do not change any existing storage layout. `WithdrawalVault` gets one immutable value and no new storage.

**A new adapter.** The DAO grants `ADD_PQ_REGISTRATION_REQUEST_ROLE` to the new adapter and revokes it from the old one. The registrants stay in the old adapter, so each owner address sets its registrant again.

**A new gateway.** `WithdrawalVault` keeps the gateway address as an immutable value. So replacing the gateway takes a new implementation of `WithdrawalVault` and role grants for the new gateway. The adapters read the new address from `WithdrawalVault`.

**Change of the request library.** The request library is internal code of `WithdrawalVault`. Any change to it, such as a new size of the proof of possession, takes a new implementation of `WithdrawalVault`.

**Switch-off.** The registration path stops when the DAO revokes `ADD_PQ_REGISTRATION_REQUEST_ROLE` from the adapters, or when the registration contract's queue is disabled. Neither needs an upgrade.

## Rationale

**Why the owner address registers, and can set a registrant.** The PQ material decides which key signs for the validator after the migration fork, so the right to register belongs to the owner address. That address can already change the node operator's other address. An owner address can be a multisig, and a node operator with many keys sends many transactions, so the owner address can hand this task to a registrant. Both addresses are then as sensitive as the validator keys (see [A stolen owner address or registrant](#a-stolen-owner-address-or-registrant)).

**Why one gateway serves all adapters, without a limit.** `WithdrawalVault` takes each kind of request from a single gateway. A limit would block honest registrations shortly before the migration fork. In exchange, an adapter that holds the role can send a request for another staking module's validator (see [A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`](#a-holder-of-add_pq_registration_request_role)).

**Why an adapter, and no PQ material in the staking module.** None of the specifications that define the PQ material is final, so this LIP does not put its format into the staking modules' storage. The adapter needs only what the staking module already returns: the owner address, the keys and the status of each key. So the staking modules stay as they are, and the DAO can replace an adapter without upgrading a staking module. The cost is that no Lido contract holds a validator's PQ material (see [Known Issues](#known-issues)).

**Why `PQRegistrationRequestAdded` carries the proof of possession.** The migration fork changes how every validator signs, and nobody knows yet what the registration data will be needed for later. So Lido logs each request in full, as `WithdrawalVault` does for its other requests. No contract keeps the proof, which makes the event its only source besides the calldata. An interface can take the proof from the event to repeat a registration, and anyone can check every Lido registration again, for example after a fault is found in the proof check. The cost is 1,668 bytes of log data per key.

## Security Considerations

### Threat model

A registration is secure only if four assumptions hold:

- The consensus layer accepts a request only if its source address is the validator's withdrawal address ([consensus-specs, `process_validator_pq_registration_request`][cs-validator-request]).
- The registration contract verifies the proof of possession and records its caller as the source address.
- An adapter that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` takes each BLS public key from its staking module.
- No two deposited keys have the same BLS public key. If two did, each of the two node operators could register PQ material for the same validator.

### Who can register

The proof of possession ties the leanXMSS public key to the BLS public key and to the chain. It does not authorize the caller ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a validator of a staking module the source address is `WithdrawalVault`, so the Lido contracts authorize the caller: the adapter accepts only the node operator's owner address and its registrant.

Copying a request from the calldata does not help a third party. The consensus layer ignores a copy sent from a different source address. The registration contract rejects a copy made for a different validator, because the proof of possession covers the BLS public key.

### A stolen owner address or registrant

A thief who holds a node operator's owner address or registrant can register their own PQ material for that node operator's validators. After the migration fork, the thief signs for those validators and can get them slashed, but cannot withdraw the stake.

Before the migration fork, the node operator can set a new registrant, register again or exit the validators. In the last blocks before the fork there is no time for that. EIP-8483 lets the migration fork ignore late requests, but no such point is defined ([EIP-8483, "Overwriting before the migration fork"][eip-8483-overwriting-before-the-migration-fork]). How Lido handles registrations right before the migration fork is the subject of future LIPs (see [Known Issues](#known-issues)).

### A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration request for any validator whose withdrawal address is `WithdrawalVault`. The request needs only a valid proof of possession for a leanXMSS key that the sender chooses. So the role controls the registration of every such validator with `0x02` withdrawal credentials. It has no rate limit and is not limited to one staking module. The DAO grants the role, and only to the adapters.

A wrong registration is public and has no effect before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway.

### ETH flows

`WithdrawalVault` receives all withdrawals of the staking modules' validators. Its new entry point sends ETH only to the registration contract, and only the fee (see [WithdrawalVault](#withdrawalvault)).

The refund is a call to the refund recipient. It is the last thing the gateway does. The adapter does nothing after the gateway returns. So a call to `registerPQMaterial` from inside the refund is a separate registration with all its checks.

### Unchecked VRF data

No contract checks the second 32 bytes of the PQ material. The proof of possession does not cover them.

### Denial of service

A third party can interfere with a registration in two ways:

- **A higher fee in a block.** After activation, a third party can push the fee up with its own requests, and a batch in the same block can then revert (see [Failure Modes](#failure-modes)). The third party pays the fee and needs a valid proof of possession for every request.
- **Requests of other parties in the queue.** A third party can add its own requests to the registration contract's queue. After activation, the consensus layer processes a limited number of requests per block, so these requests delay the ones behind them. They cannot remove or change a Lido registration. The consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations.

## Failure Modes

**The consensus layer ignores a request.** The validator keeps the registration it had, or stays without one. Nothing changes for it before the migration fork, and registration monitoring reports the request. The node operator removes the cause and registers again.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later.

**The fee rises inside a batch.** After activation, the number of requests in the current block can pass the registration contract's target while a batch is being sent. This is more likely when many node operators register in the same blocks, for example shortly before the migration fork. A later request in the batch can then carry too little ETH, and the whole call reverts. Because the call is atomic, the caller loses only gas. The caller can send the batch again in another block, or send a smaller one.

**The gateway is paused shortly before the migration fork.** The pauser committee, or someone who controls it, pauses the gateway. While the gateway is paused, no validator of the staking modules can register or change its registration, and a validator with no registration at the migration fork exits. The gateway emits `Paused` with the duration of the pause. The Reseal Manager holds `RESUME_ROLE`, and resuming before the pause ends takes a DAO vote. Otherwise the pause ends after its duration, unless the Reseal Manager extends it.

## Known Issues

- **The migration fork is loosely defined.** It has no fork epoch, and its specification is a work-in-progress draft ([consensus-specs, `pq` branch][pq-branch]). How Lido handles PQ registrations right before the migration fork, and validators whose node operators do not register, is the subject of future LIPs.
- **Validators with `0x01` withdrawal credentials cannot register.** They exit at the migration fork unless their stake moves before it to a validator with `0x02` withdrawal credentials, and that validator registers. For the `0x01` staking modules:
  - **Curated Module v1.** Its validators move to Curated Module v2 through the consolidations of [LIP-42][lip-42].
  - **Simple DVT.** It reaches its end of life before the migration fork.
  - **CSM.** If [EIP-8148][eip-8148] is included in Heze, the `0x02` CSM can use custom sweep thresholds, and node operators move there, likely by exiting their `0x01` keys and depositing to the `0x02` CSM. If it is not, CSM node operators exit their `0x01` keys before the migration fork.
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss a registration that somebody else made.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator can neither register nor set a registrant.
- **Deposits close to the migration fork.** In the current `pq` draft, a seed deposit still pending at the migration fork, and a top-up to a validator without a registration, are returned only by the sweep, up to 2^14 epochs after the fork ([consensus-specs `pq` branch, `fork.md`, Introduction][pq-fork-introduction]). Lido will need a deposit cutoff before that fork. It is out of scope of this LIP.
- **Lido contracts do not hold the leanXMSS public keys.** In the current `pq` draft, a validator's leanXMSS public key replaces its BLS public key at the migration fork. From then on, an execution layer request names the leanXMSS public key, and the consensus layer ignores a request that names a BLS public key ([consensus-specs `pq` branch, `is_legacy_pubkey`][pq-legacy-pubkey]). So `WithdrawalVault` cannot send a withdrawal or consolidation request for a validator by the BLS public key that its staking module stores. Triggerable exits ([LIP-30][lip-30]) and the consolidations of [LIP-42][lip-42] will need each validator's leanXMSS public key, for example from a proof against the beacon state. This is the subject of future LIPs.
- **A late request is lost.** The consensus layer never processes a request that is still queued at the migration fork. This includes a request from the last execution block before it.

## Links

**Normative.** An implementation of this LIP needs these documents.

- [EIP-8483: Post-Quantum Material Registration][eip-8483] (Draft, at `edba685d`)
- [consensus-specs, `specs/heze`][cs-heze] (unstable specification without a fork epoch, at `02c6914d`)
- [sys-asm#60: registration contracts][sys-asm-main] (open pull request, at `f4508ff3`). It verifies leanXMSS with one tree of height 32, so a proof of possession is 1,556 bytes. EIP-8483 at `edba685d` still gives 2,404 bytes, from the scheme before this change.
- [LIP-33: Community Staking Module v3 and Curated Module v2][lip-33]
- [LIP-34: CircuitBreaker — Programmable panic layer][lip-34]
- [LIP-42: Curated Module v2 Phase 2. ValMart][lip-42]

**Informative.**

- [consensus-specs, `pq` branch, `specs/_features/pq`][pq-branch] (migration fork, work-in-progress draft, at `ce96e033`)
- [LIP-30: Triggerable Withdrawals Framework][lip-30]
- [EIP-8148: Custom sweep threshold for validators][eip-8148] (Draft, at `fdb2d92d`)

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
[eip-8148]: https://github.com/ethereum/EIPs/blob/fdb2d92d73d8118920889f6d0afa47169879a06f/EIPS/eip-8148.md
[cs-heze]: https://github.com/ethereum/consensus-specs/tree/02c6914d339734be9aacc6c1cb627970b27c4cd4/specs/heze
[cs-validator-request]: https://github.com/ethereum/consensus-specs/blob/02c6914d339734be9aacc6c1cb627970b27c4cd4/specs/heze/beacon-chain.md#new-process_validator_pq_registration_request
[pq-branch]: https://github.com/ethereum/consensus-specs/tree/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq
[pq-fork-introduction]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/fork.md#introduction
[pq-legacy-pubkey]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/beacon-chain.md#new-is_legacy_pubkey
[pq-withdrawability-delay]: https://github.com/ethereum/consensus-specs/blob/ce96e033f01d138c72cf74f4faa1dfb80e84a08c/specs/_features/pq/beacon-chain.md#time-parameters-1
[sys-asm-main]: https://github.com/ethereum/sys-asm/blob/f4508ff3d0d8e70f080691fc65e96ed31c8b7b18/src/pq_validator_registrations/main.eas

[lip-30]: ./lip-30.md
[lip-33]: ./lip-33.md
[lip-34]: ./lip-34.md
[lip-42]: ./lip-42.md
