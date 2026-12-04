---
lip: 46
title: PQ Material Registration for Lido Validators
status: WIP
author: Vladimir Gorkavenko (@vgorkavenko)
discussions-to: TBD
created: 2026-12-02
updated: 2026-12-04
---

# LIP-46. PQ Material Registration for Lido Validators

> [!WARNING]
> **This LIP is a work in progress.** None of the Ethereum specifications that it is built on is final yet. [Links](#links) lists them with their states and versions. [Open Questions](#open-questions) lists what is not decided yet.

## Simple Summary

Ethereum plans to move validator signatures from BLS to post-quantum signatures. [EIP-8483][eip-8483] lets the withdrawal address of a validator register post-quantum (PQ) material for that validator before the move. For a validator that runs through Lido, the withdrawal address is a Lido contract. The node operator holds the validator keys but cannot send the registration.

This proposal lets node operators register PQ material for the Lido validators that they run. Only a validator with compounding (`0x02`) withdrawal credentials can register.

**Scope.** This LIP changes these parts of the protocol:

- The staking modules with `0x02` withdrawal credentials get a registration function, storage for the registered PQ material and a delay for replacements.
- A new PQ registration gateway passes the requests of these staking modules to `WithdrawalVault`.
- `WithdrawalVault` and `StakingVault` get a function that sends registration requests.
- `LidoLocator` gets the address of the gateway.
- The operator interfaces get a registration flow.
- Lido gets registration monitoring, which tracks the registrations of Lido validators.

This LIP changes only what its Specification describes. Every other part of the protocol works as it does today.

## Motivation

EIP-8483 adds an execution layer request. With it, the withdrawal address of a validator (the execution address in its withdrawal credentials) commits 64 bytes of PQ material for that validator. The first 32 bytes are a public key of the lean eXtended Merkle Signature Scheme (leanXMSS). EIP-8483 gives the other 32 bytes no meaning and states that their intended use is verifiable random function (VRF) data. The consensus layer stores one entry of PQ material for each validator, and a later request overwrites the entry. A later fork, which EIP-8483 calls the migration fork, will define how the consensus layer uses the PQ material ([EIP-8483, Abstract][eip-8483-abstract] and ["Replacing instead of dropping existing registrations"][eip-8483-replacing]).

The consensus layer authorizes a registration by its source address: it accepts a request only when the source address is the withdrawal address of the validator ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). The consensus layer has four more conditions: it knows the validator, the validator has compounding (`0x02`) withdrawal credentials, the validator has not initiated an exit, and no current registration holds the same leanXMSS public key ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]).

For a validator of a Lido staking module, the withdrawal address is `WithdrawalVault`. For a validator of an stVault, it is the `StakingVault` contract. Neither contract can send an EIP-8483 request today, so no Lido validator can register PQ material, whatever its node operator does.

The node operator chooses the PQ material: it generates the leanXMSS key, keeps the secret part, and signs with that key after the migration fork. Lido contracts hold no validator keys. The protocol therefore needs a path on which the node operator supplies the PQ material and the withdrawal address sends the request.

A validator without a registration cannot stay active after the migration fork. It gets a derived key that nobody can sign with, exits at the migration fork and becomes withdrawable at most 2^14 epochs later ([consensus-specs `pq` branch, `fork.md`, Introduction][pq-fork-introduction] and [`UNREGISTERED_VALIDATOR_WITHDRAWABILITY_DELAY`][pq-withdrawability-delay]).

## Specification

### Overview

Registration has two paths, one for each kind of withdrawal address (Figure 1).

```mermaid
---
title: Figure 1. Registration paths and the checks of each contract
config:
  flowchart:
    wrappingWidth: 320
---
flowchart TB
  accTitle: Registration paths and the checks of each contract
  accDescr: In a staking module, the owner address calls the staking module, which calls the PQ registration gateway, then WithdrawalVault, then the registration contract. In an stVault, the node operator calls StakingVault, which calls the registration contract. Each path is one transaction, and each node lists the checks of its contract. The PQ registration gateway is a new contract, and the other Lido contracts get a new function. Later, outside the transaction and after EIP-8483 activates, the consensus layer accepts or ignores each queued request.
  subgraph TX["One registration transaction"]
    subgraph SM["Staking modules"]
      owner(["Owner address<br/>of a node operator"])
      module["<b>Staking module</b><br/><i>new function</i><br/><code>registerPQMaterial</code><br/>caller = owner address<br/>keys deposited<br/>not recorded as exited<br/>or withdrawn<br/>module works with 0x02<br/>replacement open, if the<br/>PQ material changes<br/><b>stores the PQ material</b>"]
      gateway["<b>PQ registration gateway</b><br/><i>new contract</i><br/><code>addPQRegistrationRequests</code><br/>caller holds the role<br/>not paused<br/>msg.value ≥ total fee<br/><b>returns the rest of the ETH<br/>to the refund recipient</b>"]
      wv["<b>WithdrawalVault</b><br/><i>new function</i><br/><code>addPQRegistrationRequests</code><br/>caller = gateway<br/>msg.value = total fee"]
    end
    subgraph SV["stVaults"]
      no(["Node operator<br/>of the vault"])
      vault["<b>StakingVault</b><br/><i>new function</i><br/><code>registerPQMaterial</code><br/>caller = node operator<br/>msg.value ≥ total fee<br/><b>returns the rest of the ETH<br/>to the refund recipient</b>"]
    end
    rc["<b>Registration contract</b><br/><i>Ethereum, EIP-8483</i><br/>verifies the proof of possession<br/>takes the fee<br/><b>queues the request</b>"]
  end
  cl["<b>Consensus layer</b><br/><i>Ethereum, after EIP-8483 activates</i><br/>validator known<br/>source = withdrawal address<br/>0x02 withdrawal credentials<br/>no exit initiated<br/>leanXMSS public key unused<br/><b>accepts or ignores the request</b>"]
  %% The stVaults edges come first so that Mermaid draws the staking modules on the left.
  no -- ETH --> vault
  vault -- fee --> rc
  owner -- ETH --> module
  module -- all ETH --> gateway
  gateway -- total fee --> wv
  wv -- fee --> rc
  rc -. "later, from the queue" .-> cl
  classDef lido fill:#ffffff,stroke:#57606a,color:#1f2328
  classDef added fill:#dbeafe,stroke:#1a56db,stroke-width:3px,color:#1f2328
  classDef ethereum fill:#d8dee4,stroke:#57606a,color:#1f2328
  class owner,module,wv,no,vault lido
  class gateway added
  class rc,cl ethereum
  style SM fill:none,stroke:#8c959f
  style SV fill:none,stroke:#8c959f
  linkStyle 6 stroke-width:2px
  style TX fill:none,stroke:#6e7781,stroke-width:1.5px,stroke-dasharray:6 4
```

Blue with a thick border: new contract. Grey: Ethereum. Dashed frame: one transaction. Dotted arrow: later, outside that transaction.

This LIP uses these terms:

- **Owner address.** The address that `getNodeOperatorOwner` returns for a node operator: the manager address when the node operator has extended manager permissions, and the reward address otherwise.
- **Registration contract.** The EIP-8483 predeploy that receives the requests of validators.
- **Proof of possession.** A leanXMSS signature over the chain, the BLS public key and the leanXMSS public key. The registration contract verifies it.
- **Deployment.** The registration contract is deployed at its address. From then on, it verifies and queues requests. Before deployment, a registration call reverts.
- **Activation.** The fork that includes EIP-8483 activates it. From then on, the consensus layer processes the queued requests, and the fee depends on demand.
- **Migration fork.** The later fork that moves validator signatures from BLS to post-quantum signatures. From then on, the consensus layer uses the registered PQ material and no longer processes registration requests.

The caller sends the PQ material and a proof of possession for each key, with ETH for the fee of the registration contract.

A successful transaction on either path does not mean that the consensus layer holds the registration. The consensus layer processes queued requests only after EIP-8483 activates. It checks each request at processing time, ignores a request that fails a check, and does not refund the fee ([EIP-8483, "Requests queued before activation"][eip-8483-requests-queued-before-activation] and ["Ignored requests"][eip-8483-ignored-requests]).

```mermaid
---
config:
  gantt:
    useWidth: 900
    useMaxWidth: false
    leftPadding: 150
---
gantt
  title Figure 2. Before and after EIP-8483 activates
  accTitle: Before and after EIP-8483 activates
  accDescr: Before EIP-8483 activates, requests wait in the queue of the registration contract, the fee is fixed, and registration monitoring forecasts the result of each request. After EIP-8483 activates, the consensus layer processes the requests in queue order, the fee depends on demand, and registration monitoring reads the beacon state and forecasts the result of the requests that are still queued.
  dateFormat HH:mm
  axisFormat %
  todayMarker off
  tickInterval 12month

  section Ethereum
  The registration contract is deployed : milestone, m0, 00:00, 0m
  EIP-8483 activates                    : milestone, m1, 10:00, 0m
  Migration fork                        : milestone, m2, 20:00, 0m

  section Requests
  wait in the queue of the registration contract    : r1, 00:00, 10h
  the consensus layer processes them in queue order : r2, after r1, 10h

  section Fee
  fixed             : f1, 00:00, 10h
  depends on demand : f2, after f1, 10h

  section Registration monitoring
  forecast                   : s1, 00:00, 10h
  beacon state plus forecast for queued requests : s2, after s1, 10h
```

The Lido contracts in this LIP work the same way in both periods of Figure 2. When EIP-8483 activates, only the fee changes and the consensus layer starts to process the requests.

Before EIP-8483 activates, the registration contract charges a fixed fee. After EIP-8483 activates, the fee depends on demand: it rises when a block holds more requests than a target number, even within that block, and falls when later blocks hold fewer ([sys-asm#60, `main.eas`][sys-asm-main]).

A registration has no effect on the validator until the migration fork. Apart from the replacement check in `registerPQMaterial`, no Lido contract uses the stored PQ material for a decision, and `getSigningKeys` continues to return BLS public keys.

### Staking modules: registration and PQ material storage

Of the staking modules, this LIP changes only those that work with `0x02` withdrawal credentials. They share the `BaseModule` code ([LIP-33][lip-33]). [LIP-42][lip-42] adds to this code a record of the exit of each key. This LIP adds four functions, one role, and storage for PQ material and announcements.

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

/// @notice Announces a replacement of stored PQ material of a node operator.
///         The replacement opens 7 days later for 3 days.
/// @param nodeOperatorId ID of the node operator
function announcePQReplacement(uint256 nodeOperatorId) external;

/// @notice Cancels the announcement of a node operator. The caller is the owner address
///         or a holder of `CANCEL_PQ_REPLACEMENT_ROLE`.
/// @param nodeOperatorId ID of the node operator
function cancelPQReplacement(uint256 nodeOperatorId) external;
```

The staking module stores one `PQMaterial` for each key of a node operator, under its key index. A key has complete PQ material or none.

`registerPQMaterial` reverts unless all of these conditions hold:

- The staking module works with `0x02` withdrawal credentials. This mode exists today and is fixed at initialization.
- `msg.sender` is the owner address of the node operator.
- `registrations` is not empty, and no key index occurs twice in it.
- Each key index refers to a deposited key that the staking module has not recorded as exited or withdrawn.
- Each `xmssPubkey` and each `vrfData` is not zero.
- If the call replaces stored PQ material, a replacement is open for the node operator (see [Replacement of stored PQ material](#replacement-of-stored-pq-material)).

`registerPQMaterial` works in two steps:

1. For each item of `registrations`, in array order, it stores the PQ material of the key and adds a request with the BLS public key from its own storage. It emits `PQMaterialSet` for a first write and `PQMaterialReplaced` for a write over stored PQ material, including a write of the same PQ material.
2. It sends the batch to the PQ registration gateway in one call, with all of `msg.value`. As the refund recipient it passes `refundRecipient`, or `msg.sender` if `refundRecipient` is the zero address.

The call is atomic: if a check fails, or if the gateway or the registration contract reverts for one request, the staking module stores nothing, and the caller loses only gas.

When the staking module records the exit or the withdrawal of a key that has PQ material, it deletes the PQ material and emits `PQMaterialRemoved`. This applies to every function of the staking module that records an exit or a withdrawal. The consensus layer removes a registration earlier, when the validator initiates an exit or becomes the source of a consolidation ([consensus-specs feature, `initiate_validator_exit`][cs-validator-exit] and [`initiate_validator_consolidation`][cs-validator-consolidation]).

`registerPQMaterial` does not change the nonce of the staking module, because a registration does not change deposit data. The function works while the staking module is paused.

#### Replacement of stored PQ material

A registration that overwrites stored PQ material with other PQ material is a replacement. A registration of the PQ material that the key already has is not a replacement, although it emits `PQMaterialReplaced`. A replacement opens 7 days after the announcement and closes 3 days later. Both moments are included. One announcement covers all keys of the node operator. Both periods are constants of the implementation.

`announcePQReplacement` reverts unless `msg.sender` is the owner address of the node operator. It stores the time of the announcement and emits `PQReplacementAnnounced`. A new announcement replaces the earlier one and restarts the 7 days. `cancelPQReplacement` reverts unless an announcement exists and `msg.sender` is the owner address or holds `CANCEL_PQ_REPLACEMENT_ROLE`. The committee of the staking module holds this role. The function deletes the announcement and emits `PQReplacementCancelled`. Both functions work while the staking module is paused, and an announcement stays when the owner address changes.

```mermaid
---
config:
  gantt:
    useWidth: 900
    useMaxWidth: false
    leftPadding: 150
---
gantt
  title Figure 3. Replacement of stored PQ material
  accTitle: Replacement of stored PQ material
  accDescr: The owner address announces a replacement. For 7 days the replacement is closed. Then it is open for 3 days. After that a new announcement is needed. From the announcement until the replacement closes, the node operator can exit the validators, and the owner address or the committee of the staking module can cancel the announcement.
  dateFormat YYYY-MM-DD
  axisFormat %
  todayMarker off
  tickInterval 12month

  section Owner address
  announcePQReplacement : milestone, m0, 2026-01-01, 0d

  section Replacement
  closed, 7 days : r1, 2026-01-01, 7d
  open, 3 days                     : active, r2, after r1, 3d
  closed         : r3, after r2, 4d

  section Reaction
  the node operator can exit the validators   : x1, 2026-01-01, 10d
  the owner address or the staking module committee can cancel it : x2, 2026-01-01, 10d
```

### PQ registration gateway

The PQ registration gateway is a new contract in Lido core. One gateway serves all staking modules, and it is the only caller of the registration entry point in `WithdrawalVault`. It handles the fee, reads addresses and pauses in the same way as `TriggerableWithdrawalsGateway` ([LIP-30][lip-30]).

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

The call reverts unless the caller holds `ADD_PQ_REGISTRATION_REQUEST_ROLE`. The gateway does not know node operators or keys and does not check the content of a request. It handles the fee in three steps:

1. It reads the fee for one request from `WithdrawalVault`. The call reverts if `msg.value` is less than that fee multiplied by the number of requests.
2. It sends all requests to `WithdrawalVault` in one call, with exactly the total fee.
3. It returns the rest of `msg.value` to the refund recipient.

The ETH balance of the gateway is the same before and after the call.

The gateway holds the address of `LidoLocator` as an immutable value and reads the address of `WithdrawalVault` from it.

The gateway uses `PausableUntil`. While the gateway is paused, the call reverts. A pause does not affect the requests that the registration contract already holds.

Apart from the pause, the gateway has no state that opens or closes registrations, and it sets no limit on the number of requests.

### WithdrawalVault

The registration contract records its caller as the source address of a request, so `WithdrawalVault` itself calls the registration contract. The additions follow the two entry points that `WithdrawalVault` already has for withdrawal requests and consolidation requests.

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

`addPQRegistrationRequests` reverts unless the caller is `PQ_REGISTRATION_GATEWAY`. It reads the fee once and reverts unless `msg.value` equals that fee multiplied by the number of requests. It then sends the requests with the [request library](#request-library). It returns no ETH and does not check the content of a request. The entry point has the `preservesEthBalance` modifier: the ETH balance of `WithdrawalVault` is the same before and after the call.

### Request library

`WithdrawalVault` and `StakingVault` send registration requests with one library of internal functions. Each of the two contracts checks its own caller and the total fee before it calls the library.

- **Address.** The library holds the address of the registration contract as a constant. EIP-8483 has not assigned the address yet.
- **Fee.** The library reads the fee with a call to the registration contract with empty calldata. The read reverts if the call fails or the returned data is not 32 bytes.
- **Lengths.** The library checks that each BLS public key has 48 bytes, each PQ material has 64 bytes and each proof of possession has 2,404 bytes, and that the three arrays have the same length and are not empty.
- **Requests.** The caller of the library passes the fee for one request. For each request, the library calls the registration contract with that fee. The calldata is the BLS public key, the PQ material and the proof of possession, in this order. If a call fails, the library reverts with the calldata of the failed request.

A registration call reverts while the registration contract has no code at its address, because the fee read fails. It also reverts while the queue of the registration contract is disabled. EIP-8483 reserves this state for the migration fork ([EIP-8483, "System call"][eip-8483-system-call]).

If the fee rises inside a batch, the whole call reverts (see [Failure Modes](#failure-modes)).

### StakingVault

Each `StakingVault` contract is the withdrawal address of its validators, so it sends the requests itself. This LIP adds one function. It has the same caller rule and fee handling as `ejectValidators`.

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

The call reverts unless `msg.sender` is the node operator of the vault. It also reverts for zero `msg.value` and for empty arrays. The function reads the fee for one request and reverts unless `msg.value` covers that fee for all requests. It sends the requests with the request library and returns the rest of `msg.value` to the refund recipient.

The function differs from the path of the staking modules:

- `StakingVault` has no getter for the fee. A caller reads the fee from the registration contract.
- The function has no pause, as `ejectValidators` has none.
- `StakingVault` holds no list of its validators and stores no PQ material. The consensus layer ignores a request for a validator that has a different withdrawal address, and the fee of that request is lost.

### Events

Registration produces a request event on both paths and storage events in a staking module. The gateway emits no event for a request.

```solidity
/// @notice Emitted by the request library for each request
///         that it sends to the registration contract.
/// @param pubkey BLS public key of the validator (indexed: the topic is its hash)
/// @param request Exact calldata for the registration contract: the BLS public key,
///        the PQ material and the proof of possession, 2,516 bytes in total
event PQRegistrationRequestAdded(bytes indexed pubkey, bytes request);
```

The contract that sends the request emits the event: `WithdrawalVault` for a validator of a staking module, and the `StakingVault` contract for a validator of an stVault. The event is in the ABI of both contracts.

```solidity
/// @notice Emitted when a staking module stores PQ material for a key that had none.
event PQMaterialSet(
    uint256 indexed nodeOperatorId,
    uint256 indexed keyIndex,
    bytes pubkey,
    bytes32 xmssPubkey,
    bytes32 vrfData
);

/// @notice Emitted when a staking module stores PQ material for a key
///         that already had PQ material. Carries the new PQ material.
event PQMaterialReplaced(
    uint256 indexed nodeOperatorId,
    uint256 indexed keyIndex,
    bytes pubkey,
    bytes32 xmssPubkey,
    bytes32 vrfData
);

/// @notice Emitted when a staking module deletes the PQ material of a key
///         because the staking module recorded the exit or the withdrawal of the key.
event PQMaterialRemoved(uint256 indexed nodeOperatorId, uint256 indexed keyIndex);

/// @notice Emitted when the owner address announces a replacement.
event PQReplacementAnnounced(uint256 indexed nodeOperatorId);

/// @notice Emitted when an announcement is cancelled.
event PQReplacementCancelled(uint256 indexed nodeOperatorId);
```

`PQMaterialSet` and `PQMaterialReplaced` carry the BLS public key of the validator as `pubkey`, so a reader can join them with the request event and the log of the registration contract.

### LidoLocator and CircuitBreaker

A new implementation of `LidoLocator` adds the address of the PQ registration gateway, with the getter `pqRegistrationGateway()`. The staking modules read the address there. `WithdrawalVault` holds it as an immutable value.

The DAO registers the gateway in `CircuitBreaker` ([LIP-34][lip-34]) with the same pauser committee as `TriggerableWithdrawalsGateway`.

### Roles

The pause role and the resume role of the gateway have the same holders as the roles of `TriggerableWithdrawalsGateway` ([LIP-30][lip-30], [LIP-34][lip-34]).

| Role | Contract | Holder | Allows |
|---|---|---|---|
| `DEFAULT_ADMIN_ROLE` | PQ registration gateway | Aragon Agent | Grant and revoke the other roles of the gateway |
| `ADD_PQ_REGISTRATION_REQUEST_ROLE` | PQ registration gateway | Each staking module with `0x02` withdrawal credentials | Call `addPQRegistrationRequests` |
| `PAUSE_ROLE` | PQ registration gateway | `CircuitBreaker`, Reseal Manager of Dual Governance | Pause the gateway |
| `RESUME_ROLE` | PQ registration gateway | Reseal Manager of Dual Governance | Resume the gateway |
| `CANCEL_PQ_REPLACEMENT_ROLE` | Each staking module with `0x02` withdrawal credentials | Committee of the staking module | Call `cancelPQReplacement` for any node operator |

### Off-chain components

The off-chain parts cover the checks of the consensus layer, which the contracts in this LIP do not repeat. They do not enforce anything.

#### Registration monitoring

The contracts in this LIP do not learn whether the consensus layer accepts a request. Lido therefore needs registration monitoring for the validators of its staking modules and of the stVaults connected to `VaultHub`.

Registration monitoring forecasts whether the consensus layer accepts each queued request ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]). After EIP-8483 activates, it also reads the registrations from the beacon state. It lists every validator that has neither a registration nor a queued request.

For a validator of a staking module, registration monitoring compares the PQ material in the staking module with the forecast or with the beacon state. It reports each difference, each ignored request, each change of the stored PQ material and each announcement of a replacement. It should also report malformed PQ material and any leanXMSS public key or BLS public key that repeats among Lido validators.

#### Operator interfaces

The interface of the staking modules, the interface of stVaults and the command-line tool of stVaults get a registration flow.

Before an interface sends the call, it should repeat the checks of the contracts and of the consensus layer, and it should verify each proof of possession. It should not block a call that re-sends the PQ material that the consensus layer already holds for the same validator (see [Failure Modes](#failure-modes)).

#### Node operators

- The PQ material and the proof of possession are public. They are in the calldata and in the Lido events, and the PQ material is also in the log of the registration contract. The PQ material must not contain secret key material ([EIP-8483, "Public PQ material"][eip-8483-public-pq-material]).
- A node operator should send more ETH than the expected total fee, because the fee can change before the transaction is included. The rest of the ETH returns to the refund recipient.
- A node operator should use a leanXMSS key for one validator on one chain only. Every proof of possession signs with the same leaf of the key, and a leaf must sign only once.
- To change the PQ material of a validator in a staking module, the owner address first calls `announcePQReplacement` and waits 7 days. The new PQ material needs a new leanXMSS key, even when only the VRF data changes: the consensus layer ignores a request whose leanXMSS public key is already in a registration, including the registration of the same validator.
- A node operator should watch for announcements of a replacement that it did not make: such an announcement is a sign of a stolen owner address.

### Upgradability

The DAO controls every upgrade in this LIP.

| Contract | Change | Upgrade path |
|---|---|---|
| PQ registration gateway | New contract | Not upgradable, no proxy |
| `WithdrawalVault` | New implementation with the entry point and the gateway address. A new `finalizeUpgrade_vN` function raises its contract version by one | `WithdrawalsManagerProxy`, existing |
| Staking modules with `0x02` withdrawal credentials | New implementations with the four functions, the role and the storage of this LIP | `OssifiableProxy`, existing |
| `StakingVault` | New implementation with `registerPQMaterial` | `PinnedBeaconProxy` behind one beacon. One beacon upgrade changes all `StakingVault` contracts that are not ossified |
| `LidoLocator` | New implementation with the gateway address | `OssifiableProxy`, existing |

The upgrades change no existing storage layout. The staking modules get new storage for the PQ material and for the announcements. `WithdrawalVault` gets one immutable value and no new storage.

**A new gateway.** `WithdrawalVault` holds the gateway address as an immutable value. A new gateway therefore needs a new implementation of `WithdrawalVault`, a new implementation of `LidoLocator` with the new address, and the role grants of the new gateway.

**Change of the request library.** The request library is internal code of `WithdrawalVault` and `StakingVault`. A change to the library, for example a new size of the proof of possession, needs new implementations of both contracts.

**Switch-off.** The registration path of the staking modules stops when the DAO revokes `ADD_PQ_REGISTRATION_REQUEST_ROLE` from the staking modules, or when the queue of the registration contract is disabled. Neither case needs an upgrade of a staking module.

## Rationale

**Why the owner address registers, with a direct call to the staking module.** The PQ material sets the key that signs for the validator after the migration fork, so the right to register belongs to the owner address: this address can already change the other address of the node operator, and `voluntaryEject` accepts only it. The owner address calls the staking module directly. If the gateway were the entry point, a fault in it could write PQ material for any node operator. This makes the owner address as sensitive as the validator keys (see [A stolen owner address](#a-stolen-owner-address)).

**Why one gateway serves all staking modules, without a limit.** `WithdrawalVault` accepts each kind of request from one gateway. A limit would stop honest registrations shortly before the migration fork. In exchange, a staking module with the role can send a request for a validator of another staking module (see [A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`](#a-holder-of-add_pq_registration_request_role)).

**Why the staking module stores the PQ material at registration.** After the migration fork, the consensus layer ignores a request that names a validator by its BLS public key ([consensus-specs `pq` branch, `process_withdrawal_request`][pq-withdrawal-request]). The migration fork can arrive at short notice, and without stored PQ material Lido cannot send an exit request until a consensus layer proof brings the new public key on chain. The cost is that a new format of the leanXMSS key needs an upgrade of the staking modules.

**Why the node operator of an stVault registers, and nothing is stored.** The node operator holds the validator keys, and a registration by the vault owner would need changes in `VaultHub` and a new `Dashboard`. `StakingVault` stores nothing, because each of its functions that acts on a validator takes the public key from the caller. The requests of stVaults therefore exist only in logs (see [Known Issues](#known-issues)).

**Why the request event carries the proof of possession.** The migration fork changes how every validator signs, and the later uses of the registration data are not known yet. Lido therefore logs each request in full, as `WithdrawalVault` does for its other requests. Neither the registration contract nor the staking module keeps the proof, so the event is its only source besides the calldata. From the event, an interface takes the proof for a repeated registration, and anyone can check every Lido registration again, for example after a fault is found in the proof check. The cost is 2,516 bytes of log data for each key.

**Why a replacement has a delay.** Without a delay, a thief that holds the owner address can replace the PQ material in the last blocks before the migration fork, when nobody can react. With the delay, the announcement is public for 7 days before a replacement is possible. In that time the node operator can exit the validators, or the committee of the staking module can cancel the announcement. A replacement stays open for only 3 days, because a thief can also use an announcement that the owner address made earlier. An honest correction of stored PQ material also takes at least 7 days (see [Failure Modes](#failure-modes)).

## Security Considerations

### Threat model

The security of a registration depends on four assumptions:

- The consensus layer accepts a request only when its source address is the withdrawal address of the validator ([consensus-specs feature, `process_validator_pq_registration_request`][cs-validator-request]).
- The registration contract verifies the proof of possession and records its caller as the source address.
- A staking module that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` takes each BLS public key from its own storage.
- Two deposited keys never have the same BLS public key. With such a pair, each of the two node operators could register PQ material for the same validator.

### Who can register

The proof of possession binds the leanXMSS public key to the BLS public key and to the chain. It does not authorize the caller ([EIP-8483, "Authorization by source address"][eip-8483-authorization-by-source-address]). For a Lido validator, the source address is a Lido contract, so the Lido contracts authorize the caller: the owner address in a staking module, and the node operator of the vault in `StakingVault`. In a staking module, the right to register moves with the owner address when it changes.

A third party that copies a request from the calldata cannot use it. The consensus layer ignores a copy that comes from a different source address. The registration contract rejects a copy for a different validator, because the proof of possession covers the BLS public key.

### A stolen owner address

A thief that holds the owner address of a node operator can register its own PQ material for the validators of that node operator. After the migration fork, the thief signs for those validators and can cause a slashing, but it cannot withdraw the stake.

A replacement of stored PQ material needs a public announcement and a delay of 7 days. In that time the node operator can exit the validators, even without the owner address: a voluntary exit needs only the validator key, and it removes the registration ([consensus-specs feature, `initiate_validator_exit`][cs-validator-exit]). The committee of the staking module can cancel the announcement, but it cannot write PQ material, and the thief can announce again.

The announcement rule does not cover a key that has no PQ material: a thief can register it at once, even in the last blocks before the migration fork. EIP-8483 allows the migration fork to ignore late requests, but no such point is defined ([EIP-8483, "Overwriting before the migration fork"][eip-8483-overwriting-before-the-migration-fork]). The announcement rule also does not cover the 3 days in which a replacement that the owner address announced is open. The owner address can cancel the announcement to close it earlier.

For an stVault, there is no delay, and the node operator address cannot change. If it is stolen, the vault owner can exit the validators before the migration fork.

### A holder of `ADD_PQ_REGISTRATION_REQUEST_ROLE`

A contract that holds `ADD_PQ_REGISTRATION_REQUEST_ROLE` can send a registration request for any validator whose withdrawal address is `WithdrawalVault`. The request needs only a valid proof of possession for a leanXMSS key that the sender chooses. The role therefore controls the registration of every such validator with `0x02` withdrawal credentials. It has no rate limit and no scope by staking module (see "Why one gateway serves all staking modules" in [Rationale](#rationale)). The DAO grants the role, and only to the staking modules.

A wrong registration is public and has no effect before the migration fork. The DAO can revoke the role, and the pauser committee can pause the gateway. The gateway cannot write to the storage of a staking module: only the staking module writes its PQ material, and only for the owner address of the node operator.

### ETH flows

`WithdrawalVault` receives all withdrawals of the validators of the staking modules. Its new entry point sends ETH only to the registration contract, and only the fee (see [WithdrawalVault](#withdrawalvault)).

The refund is a call to the refund recipient. It is the last step of the gateway, as in `TriggerableWithdrawalsGateway`, and the last step of `StakingVault`. The staking module writes its storage before it calls the gateway and does nothing after the gateway returns, so a call to `registerPQMaterial` from inside the refund is a separate registration with all its checks.

### Unchecked VRF data

A validator with wrong VRF data cannot propose a valid block after the migration fork, and it cannot change its VRF data then. The migration fork uses the second 32 bytes of the PQ material as the VRF root ([consensus-specs `pq` branch, `compute_validators`][pq-compute-validators]). No contract checks these bytes, except that a staking module rejects a zero value, and the proof of possession does not cover them. A check of these bytes is an [open question](#open-questions).

### Denial of service

A third party can interfere with a registration in two ways:

- **A higher fee in a block.** After EIP-8483 activates, a third party can raise the fee with its own requests, and a batch in the same block can then revert (see [Failure Modes](#failure-modes)). The third party pays the fee and needs a valid proof of possession for each request.
- **Requests of other parties in the queue.** A third party can add its own requests to the queue of the registration contract. After EIP-8483 activates, the consensus layer processes a limited number of requests in each block, so these requests delay later requests. They cannot remove or change a Lido registration: the consensus layer ignores a request from a different source address before it compares the leanXMSS public key with the other registrations.

## Failure Modes

**The stored PQ material differs from the consensus layer.** The consensus layer ignored the request, or the staking module holds wrong PQ material. Nothing changes for the validator before the migration fork, and registration monitoring reports the difference. If the stored PQ material is correct, the owner address sends it again without an announcement. If it is wrong, the owner address announces a replacement and registers the correct PQ material 7 days later.

A request is ignored, for example, when the consensus layer processes it before it adds the validator of a new deposit. The same request, with the same proof of possession, is valid later.

**The fee rises inside a batch.** After EIP-8483 activates, the number of requests in the current block can pass the target of the registration contract while a batch is sent. This is more likely when many node operators register in the same blocks, for example shortly before the migration fork. A later request in the batch can then carry too little ETH, and the whole call reverts. The call is atomic, so the caller loses only gas. The caller sends the batch again in another block, or sends a smaller batch.

**The gateway is paused shortly before the migration fork.** The pauser committee, or a party that controls it, pauses the gateway. During the pause, no validator of the staking modules can register or change its registration, and a validator that has no registration at the migration fork exits. stVaults are not affected. The gateway emits `Paused` with the duration of the pause. The Reseal Manager holds `RESUME_ROLE`, and a resume before the end of the pause needs a DAO vote. Without a resume, the pause ends after its duration, unless the Reseal Manager extends it.

## Known Issues

- **Validators with `0x01` withdrawal credentials cannot register.** Such a validator exits at the migration fork. Its stake can first move to a validator with `0x02` withdrawal credentials, and that validator can register.
- **No notice to the node operator.** A node operator can miss an ignored request. It can also miss an announcement or a registration that somebody else made.
- **No Lido contract stores the requests of stVaults.** They are only in the calldata, in the request events and in the log of the registration contract.
- **Ossified vaults.** An ossified `StakingVault` contract keeps the implementation that it had when it was ossified. If that implementation has no `registerPQMaterial`, the node operator cannot register, the validators of the vault exit at the migration fork, and their balance returns to the vault. An ossified `StakingVault` contract cannot be connected to `VaultHub`.
- **An owner address that cannot make calls.** If the reward address is a contract that cannot make arbitrary calls, and extended manager permissions are off, the node operator cannot register. The same node operator cannot call `voluntaryEject` today.
- **A late request is lost.** The consensus layer never processes a request that is still queued at the migration fork, including a request from the last execution block before it.
- **A correction needs 7 days.** A node operator that finds wrong PQ material less than 7 days before the migration fork cannot replace it, unless a replacement is already announced.

## Open Questions

> [!NOTE]
> This section is temporary: it is removed before the status of the LIP changes.

- **Check of the VRF data.** TBD. The check and its place depend on the data that key generation tooling exports. The content of the registration call and the check in the operator interfaces depend on this decision.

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
[cs-validator-consolidation]: https://github.com/ethereum/consensus-specs/blob/070cfc8d5c40a2001a360b8f859269e29b50bada/specs/_features/eip8483/beacon-chain.md#modified-initiate_validator_consolidation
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
