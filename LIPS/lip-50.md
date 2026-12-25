---
lip: 50
title: Post-Quantum Deposits for Lido Core
status: WIP
author: George Avsetsin
discussions-to: TBD
created: 2026-12-18
updated: 2026-12-20
---

# LIP-50. Post-Quantum Deposits for Lido Core

> **Work in progress.** Ethereum has yet to finalize the deposit contract and consensus rules for Izar. This LIP assumes the preregistration extension to [EIP-8394](https://eips.ethereum.org/EIPS/eip-8394) proposed in [Ethereum PR #12968](https://github.com/ethereum/EIPs/pull/12968). It also assumes that the consensus layer will credit a top-up submitted immediately after finalization.
>
> This draft assumes that validator keys have already migrated from BLS to XMSS. It leaves the migration procedure to [LIP-49](./lip-49.md).

## Simple Summary

This LIP proposes to simplify Lido Core deposits using Ethereum's new deposit contract. It changes how node operators upload validator keys and how Lido funds validators.

Node operators upload their post-quantum keys to a staking module. As part of the upload, `StakingRouter` preregisters the keys with Ethereum's deposit contract before Lido sends any ETH. The contract prevents duplicate registrations and binds each key to Lido's withdrawal address and the validator's max effective balance.

Ethereum now protects deposits from front-running, so Lido no longer needs the Deposit Security Module (DSM) or its off-chain infrastructure. A single pausable `DepositGateway` replaces the DSM. Only the authorized depositor can request seed deposits and top-ups. Both operations share a single ETH limit that `StakingRouter` replenishes over time.

## Motivation

[EIP-8394](https://eips.ethereum.org/EIPS/eip-8394) proposes a new deposit contract for Ethereum's transition to post-quantum signatures. Lido Core must adopt it at Izar to continue funding new and existing validators.

The new contract would protect deposits from front-running at the protocol level, allowing Lido to retire the Deposit Security Module (DSM) and its supporting off-chain infrastructure.

## Specification

### Prerequisites

This LIP builds on [LIP-42 (ValMart Phase 2)](./lip-42.md) and [LIP-44](./lip-44.md) and assumes that both upgrades are already in place.

The following assumptions apply to staking modules.

- **Legacy modules.** All modules based on `NodeOperatorsRegistry` have been phased out. Their validators have fully withdrawn or consolidated into other modules, and the Accounting Oracle has delivered the final reports. These modules remain in the `Stopped` state, with deposits and reward distribution disabled.
- **Active modules.** All active modules share the [staking-modules codebase](https://github.com/lidofinance/staking-modules), which this LIP proposes to update to support the new deposit flow.

By the time Lido Core starts using the new deposit contract, all unused BLS keys have been removed and existing validators have migrated to leanXMSS (XMSS) keys. [LIP-49](./lip-49.md) covers this migration.

The transition of stVaults to post-quantum validator keys and signatures is outside the scope of this LIP.

### Ethereum deposit contract

The deposit contract proposed in [EIP-8394](https://eips.ethereum.org/EIPS/eip-8394) separates validator registration from top-ups. It tracks registered public keys and prevents the same key from being registered twice.

#### Validator registration

A single transaction can register and fund a new validator. For delegated staking, the proposed [preregistration extension](https://github.com/ethereum/EIPs/pull/12968) lets a staking pool split this process into two steps.

1. **Preregistration.** The contract checks that the public key is `unused`, verifies the operator's XMSS signature and stores a commitment to the signed data. The key becomes `preregistered`. This step requires no ETH and sends no request to the consensus layer.
2. **Finalization.** Anyone can fund the key by supplying the original signed data and choosing the deposit amount. The contract checks the data against the commitment and marks the key `occupied`. It no longer needs the operator's signature.

This two-step process protects staking pools from deposit front-running. If someone registers the key first, the pool's preregistration fails before it sends any ETH. Once the pool preregisters the key, nobody can change the withdrawal address or other signed settings.

#### Validator top-ups

Only keys marked `occupied` in the deposit contract can receive top-ups. This includes the XMSS keys of existing validators, which the execution layer adds to the registry as it forwards [EIP-8483 registration requests](https://eips.ethereum.org/EIPS/eip-8483) before Izar. Since a top-up leaves the registration unchanged, the contract accepts the public key and the amount without verifying a signature.

#### Deposit contract interface

The following pseudocode describes the operations used throughout this LIP. Amounts are in gwei.

```solidity
enum KeyStatus { Unused, Preregistered, Occupied }

function preregister(bytes calldata record, bytes calldata proof) external;

function finalizePreregistration(
    bytes calldata record, uint256 amount
) external payable;

function topUp(bytes calldata pubkey, uint256 amount) external payable;

function keyStatus(bytes calldata pubkey) external view returns (KeyStatus);
```

### Validator key management

Staking modules now ask `StakingRouter` to preregister validator keys with Ethereum's deposit contract during upload. This changes the data node operators submit and how staking modules store it for future deposits.

Preregistration also removes the need for key vetting and unvetting. Node operators can still remove unused keys from a staking module, but their preregistration in Ethereum's deposit contract remains permanent.

#### Key requirements

For each validator, the node operator generates a [leanXMSS](https://eips.ethereum.org/EIPS/eip-8530) key pair and a verifiable random function (VRF) root for RANDAO reveals. Both the public key and the VRF root must be nonzero.

To prepare the key for upload, the operator combines these values with the deposit settings returned by `StakingRouter.getDepositSettings(moduleId)`.

The resulting 120-byte registration record has the following format.

| Field in signing order | Size | Provided by |
| --- | --- | --- |
| XMSS public key | 40 bytes | Node operator |
| VRF root | 40 bytes | Node operator |
| Withdrawal address | 32 bytes | `StakingRouter` |
| Max effective balance | 8 bytes | Staking module |

The operator signs this record with the validator's private key. The signature serves as a proof of possession and binds the registration to the chain and the deposit contract. The deposit amount is chosen at finalization and is not part of the signed record.

#### Deposit settings

`StakingRouter` supplies the same `WithdrawalVault` address for all Lido Core modules. The 32-byte field in the registration record contains this 20-byte address.

The validator's max effective balance (MaxEB) sets the threshold for automatic partial withdrawals. Once the validator reaches MaxEB, Ethereum can send any excess balance to `WithdrawalVault`. The staking module also uses MaxEB to calculate top-up capacity.

Each module validates and stores MaxEB once, during initialization or the [upgrade vote](#upgradability). This ensures that seed deposits use the same value operators signed at upload. The router checks that MaxEB is set when it registers the module. Modules configured for `0x01` must use 32 ETH. The proposed value for CMv2 accounts for the planned validator consolidations.

| Staking module | Proposed MaxEB |
| --- | ---: |
| CSM `0x01` | 32 ETH |
| CSM `0x02` | 2,048 ETH |
| CMv2 | 8,192 ETH |

`StakingRouter.getDepositSettings(moduleId)` returns the last 40 bytes of the [signed record](#key-requirements). Upload tools can append these bytes directly to the public key and VRF root.

```solidity
// StakingRouter
function getDepositSettings(uint256 moduleId) external view returns (bytes memory);
// Removed
// function setWithdrawalCredentials(bytes32 withdrawalCredentials) external;

// Staking module
function getMaxEffectiveBalance() external view returns (uint64); // gwei
```

#### Key upload and preregistration

Staking modules preregister validator keys with Ethereum's deposit contract during upload. An upload succeeds only if the deposit contract accepts every key in the batch. Preregistration requires no ETH and remains available while `DepositGateway` is paused.

The ABI of `addValidatorKeysETH`, `addValidatorKeysStETH` and `addValidatorKeysWstETH` stays the same. Upload tools must change how they encode two arguments, which the onboarding gates forward unchanged.

- `publicKeys` contains one 80-byte pair per validator, with the 40-byte XMSS public key followed by its 40-byte VRF root.
- `signatures` contains one proof of possession per key, in the same order. All proofs in a batch must be nonempty and have the same length.

The module requires exactly `80 × keysCount` bytes in `publicKeys`. Legacy BLS uploads contain only 48 bytes per key, so they always revert before preregistration.

After checking operator permissions, the bond and key limits, the module sends the batch and its MaxEB to `StakingRouter`. The router accepts calls only from registered modules.

```solidity
// StakingRouter
function preregisterValidatorKeys(
    uint64 maxEffectiveBalanceGwei,
    bytes calldata keysAndRoots,
    bytes calldata proofs
) external;
```

The router combines the supplied MaxEB with Lido's withdrawal address to reconstruct each [signed record](#key-requirements). If the operator signed a different withdrawal address or MaxEB, Ethereum's deposit contract rejects the signature.

```mermaid
sequenceDiagram
    actor Op as Node operator
    participant R as StakingRouter
    participant M as Staking module
    participant D as Ethereum<br/>deposit contract

    Op->>M: Upload public keys, VRF roots and proofs of possession
    M->>M: Check permissions, bond, key limits and batch size
    M->>R: preregisterValidatorKeys(maxEB, keysAndRoots, proofs)
    R->>R: Verify caller and check batch format
    loop For each key
        R->>R: Check the key and VRF root<br/>and build the 120-byte record
        R->>D: preregister(record, proof) with 0 ETH
        D->>D: Check that the key is unused,<br/>verify the signature and preregister the key
    end
    R-->>M: Batch preregistered
    M->>M: Store each key and VRF root<br/>under the operator ID and key index
```

If any call fails, the transaction rolls back all preregistrations and bond changes in the batch. Otherwise, the module stores the keys in upload order and emits `SigningKeyAdded` for each key, followed by `TotalSigningKeysCountChanged` for the batch. The keys remain unused until Lido makes the seed deposits.

**Events.** The ABI of `SigningKeyAdded` and `SigningKeyRemoved` stays the same, but indexers must now expect a 40-byte XMSS public key in `pubkey` instead of a 48-byte BLS key. Neither event includes the VRF root.

#### Key storage and retrieval

For each new validator, the module stores the XMSS public key and VRF root. Together with the [deposit settings](#deposit-settings), these fields let the router reconstruct the signed record for the seed deposit. The module does not store the signature.

The operator ID and key index still determine the first storage slot `B`. A new record uses three of the five slots previously allocated to a BLS key and its signature. The module leaves the last two slots untouched. Each row below shows one 32-byte slot, with the most significant byte on the left.

```mermaid
block-beta
    columns 5
    b["Slot B"]       keyHead["XMSS public key<br/>First 32 bytes"]:4
    b1["B + 1"]  keyTail["Public key<br/>Last 8 bytes"] vrfHead["VRF root<br/>First 8 bytes"] validatorIndex["Validator index<br/>16 bytes"]:2
    b2["B + 2"]  vrfTail["VRF root<br/>Last 32 bytes"]:4

    classDef slotLabel fill:none,stroke:none
    classDef key fill:#4285df,fill-opacity:0.16,stroke:#4285df
    classDef vrf fill:#23ad8b,fill-opacity:0.16,stroke:#23ad8b
    classDef idx fill:#94a3b8,fill-opacity:0.12,stroke:#94a3b8
    class b,b1,b2 slotLabel
    class keyHead,keyTail key
    class vrfHead,vrfTail vrf
    class validatorIndex idx
```

`getSigningKeys` keeps its ABI and returns concatenated 40-byte XMSS public keys for both migrated and new validators. `getVRFRoots` accepts the same range and returns one 40-byte root per key in the same order. For validators that had already exited at migration, the stored VRF root may be 40 zero bytes.

```solidity
// Staking module
function getSigningKeys(
  uint256 nodeOperatorId,
  uint256 startIndex,
  uint256 keysCount
) external view returns (bytes memory keys);

function getVRFRoots(
  uint256 nodeOperatorId,
  uint256 startIndex,
  uint256 keysCount
) external view returns (bytes memory roots);

// Removed
// function getSigningKeysWithSignatures(
//   uint256 nodeOperatorId,
//   uint256 startIndex,
//   uint256 keysCount
// ) external view returns (bytes memory keys, bytes memory signatures);
```

#### Vetting and unvetting

Preregistration replaces [optimistic vetting](./lip-33.md#invalid-keys). Since Ethereum's deposit contract rejects duplicate keys and invalid signatures at upload, staking modules no longer need to track vetted keys or support unvetting.

Staking modules now calculate the number of depositable keys from all unused keys, subject to the existing bond requirements and operator target limits.

The following methods, roles and events are removed.

| Contract | Removed |
| --- | --- |
| Staking router | `decreaseStakingModuleVettedKeysCountByNodeOperator`, `STAKING_MODULE_UNVETTING_ROLE` |
| Staking modules | `decreaseVettedSigningKeysCount`, `VettedSigningKeysCountChanged`, `VettedSigningKeysCountDecreased` |

For backward compatibility, `getNodeOperator` retains the `totalVettedKeys` field and returns `totalAddedKeys` in its place. Integrations should use `depositableValidatorsCount` to determine how many keys can receive a seed deposit.

#### Removing unused keys

The node operator's manager can still remove unused keys from the staking module until Lido makes a seed deposit, even if a third party has already finalized their registration.

Removing a key from the module does not cancel its preregistration in Ethereum's deposit contract. Anyone can still finalize it, and no node operator can upload the same key again, even to another staking module.

### Deposit flow

Lido Core continues to fund validators through two types of deposits. A **seed deposit** provides the initial 32 ETH required for validator activation. A **top-up** increases the balance of a validator that Lido has already funded.

Both operations now go through a single `DepositGateway`, which replaces the DSM. The gateway controls access to deposits, while `StakingRouter` enforces a shared deposit limit and sends ETH to Ethereum's new deposit contract.

The existing allocation rules still determine how ETH is distributed across staking modules and node operators.

#### DepositGateway

`DepositGateway` provides a single entry point for seed deposits and top-ups. It verifies that the caller has the `DEPOSITOR_ROLE` and that deposits are not paused, then forwards the request to `StakingRouter` unchanged. The gateway holds no ETH and requires no guardian signatures.

The gateway is a non-upgradeable contract deployed with the address of the existing `StakingRouter` proxy. The router accepts deposit and top-up requests only from the gateway registered in `LidoLocator`.

```solidity
// LidoLocator
function depositGateway() external view returns (address);

// Removed
// function depositSecurityModule() external view returns (address);

// DepositGateway — new
IDepositRouter public immutable STAKING_ROUTER;

function deposit(uint256 moduleId, uint256 maxKeys) external;

function topUp(
    uint256 moduleId,
    uint256[] calldata keyIndices,
    uint256[] calldata operatorIds,
    uint256[] calldata topUpLimits
) external;

function isPaused() external view returns (bool);
function pauseFor(uint256 durationSeconds) external;
function resume() external;
```

The DAO manages access to the gateway through the following roles.

| Role | Holder | Permission |
| --- | --- | --- |
| `DEFAULT_ADMIN_ROLE` | DAO Agent | Grant and revoke gateway roles. |
| `DEPOSITOR_ROLE` | Depositor Bot's delegation contract under the [Execution Delegation Framework (EDF)](./lip-37.md) | Request seed deposits and top-ups. |
| `PAUSE_ROLE` | [CircuitBreaker](./lip-34.md) | Pause both operations for the configured duration. |
| `RESUME_ROLE` | DAO Agent | Resume operations before the pause expires. |

The DAO registers the gateway with `CircuitBreaker` and assigns a pauser. A pause blocks all seed deposit and top-up requests, including those that only advance the deposit queue. Key uploads and preregistration remain available independently of the gateway.

#### Shared deposit limit

`StakingRouter` replaces the per-module DSM limits with a single rate limit shared across all staking modules, seed deposits and top-ups. The limit bounds the amount of ETH Lido can deposit while the protocol responds to an incident.

**How the limit works.** The router maintains an ETH allowance that decreases with each deposit and replenishes over time, following the same `RateLimit` model as `ConsolidationGateway` and `ValidatorsExitBus`.

The DAO configures the limit through `DEPOSIT_LIMIT_MANAGER_ROLE` using three parameters.

| Parameter | Description |
| --- | --- |
| `maxDepositBalanceEth` | Maximum available allowance, at least 32 ETH. |
| `balancePerFrameEth` | Amount of ETH restored after each interval, up to the maximum allowance. |
| `frameDurationInSec` | Duration of each refill interval in seconds. |

The allowance starts full and continues to replenish during a pause. Deposits do not reset the refill interval. When the DAO changes the parameters, the router applies any accrued refills under the previous settings, caps the remaining allowance at the new maximum and starts a new interval.

```solidity
// StakingRouter
LimitData depositLimit; // field in RouterState

function setDepositLimit(
    uint256 maxDepositBalanceEth,
    uint256 balancePerFrameEth,
    uint256 frameDurationInSec
) external;

function getDepositLimitFullInfo() external view returns (
    uint256 maxDepositBalanceEth,
    uint256 balancePerFrameEth,
    uint256 frameDurationInSec,
    uint256 prevDepositBalanceEth,
    uint256 currentDepositBalanceEth
);

event DepositLimitSet(
    uint256 maxDepositBalanceEth,
    uint256 balancePerFrameEth,
    uint256 frameDurationInSec
);
```

**Deposit budget.** For each request, the router calculates the module's allocation using the ETH currently available in the Lido buffer. It then caps the allocation by the remaining allowance.

```python
available = Lido.getDepositableEther()
allocation = getModuleDepositAllocation(moduleId, available, isTopUp)
budget = min(allocation, currentDepositBalanceEth * WEI_PER_ETH)
```

The router deducts only the amount it actually deposits. Both operations share the same allowance, including within a single block. If any deposit fails, the entire batch reverts and the allowance remains unchanged.

**Removal of DSM limits.** The router no longer limits the number of deposits per block or requires a minimum distance between deposits. It also stops tracking the time and block of the last deposit for each module.

The following fields remain in the `StakingModule` response for backward compatibility and always return zero.

- `maxDepositsPerBlock`
- `minDepositBlockDistance`
- `lastDepositAt`
- `lastDepositBlock`

`StakingModuleConfig` and `updateStakingModule` no longer accept the two DSM limits. Calls using the previous function selectors revert.

```solidity
// StakingRouter — updated
function addStakingModule(
    string calldata name,
    address moduleAddress,
    StakingModuleConfig calldata config
) external;

function updateStakingModule(
    uint256 moduleId,
    uint256 stakeShareLimit,
    uint256 priorityExitShareThreshold,
    uint256 stakingModuleFee,
    uint256 treasuryFee
) external;

// Removed
// function getStakingModuleMaxDepositsPerBlock(uint256 moduleId) external view returns (uint256);
// function getStakingModuleMinDepositBlockDistance(uint256 moduleId) external view returns (uint256);
// function getStakingModuleLastDepositBlock(uint256 moduleId) external view returns (uint256);
// function getStakingModuleStateDeposits(uint256 moduleId) external view returns (ModuleStateDeposits memory);
```

#### Seed deposits

A seed deposit is Lido's first payment of 32 ETH for a key. In the usual case, `StakingRouter` finalizes the key's preregistration with Ethereum's deposit contract. The contract has already verified the operator's signature at upload, so the router only needs to reconstruct the [signed record](#key-requirements).

**Key selection.** The Depositor Bot requests seed deposits for a staking module through `DepositGateway`. The bot sets `maxKeys` to limit the batch size based on gas costs and Ethereum's deposit limits. The staking module selects the keys.

The unused `depositCalldata` parameter is replaced by `maxKeys` in `StakingRouter.deposit` and removed from `obtainDepositData` in staking modules.

```solidity
// StakingRouter — updated
function deposit(uint256 moduleId, uint256 maxKeys) external;

// Staking module — updated
function obtainDepositData(uint256 depositsCount)
    external returns (bytes memory records, uint64 maxEffectiveBalanceGwei);
```

The router limits the batch to the smaller of `maxKeys` and the number of 32 ETH deposits the [deposit budget](#shared-deposit-limit) covers. If the limit is zero, the transaction reverts before key selection.

The module returns the selected public keys and VRF roots as 80-byte pairs in allocation order, together with the module's MaxEB. To finalize a preregistration, the router appends Lido's withdrawal address and MaxEB to the pair to reconstruct the 120-byte registration record.

**Deposit execution.** The router withdraws the total amount from Lido in a single call and checks each key's status in Ethereum's deposit contract to determine how to send the 32 ETH.

```mermaid
sequenceDiagram
    actor Bot as Depositor Bot
    participant G as DepositGateway
    participant L as Lido
    participant R as StakingRouter
    participant M as Staking module
    participant D as Ethereum<br/>deposit contract

    Bot->>G: deposit(moduleId, maxKeys) via EDF
    G->>R: deposit(moduleId, maxKeys)
    R->>L: getDepositableEther()
    L-->>R: Available ETH
    R->>R: Calculate budget and key limit
    R->>M: obtainDepositData(limit)
    M->>M: Select keys and mark them as used
    M-->>R: Public keys, VRF roots and MaxEB
    R->>R: Deduct batch amount from allowance
    R->>L: withdrawDepositableEther(32 ETH × count, count)
    L->>R: receiveDepositableEther()
    loop Each selected key
        R->>D: keyStatus(pubkey)
        D-->>R: Key status
        alt Preregistered
            R->>R: Reconstruct registration record
            R->>D: finalizePreregistration(record, amount) with 32 ETH
        else Occupied
            R->>D: topUp(pubkey, amount) with 32 ETH
        else Unused
            R->>R: Revert transaction
        end
    end
```

**Third-party finalization.** If someone else finalizes the preregistration first, the key is `occupied` on Ethereum but still unused in Lido. The router sends the full 32 ETH through `topUp`, even if the module disables regular top-ups. Lido counts this payment as a seed. The [external contribution](#security-considerations) affects Lido's reported balance like a donation.

**Ethereum's per-block limits.** Ethereum limits initial deposits and top-ups separately. A seed batch can use both quotas because the payment method depends on each key's status at execution. The router relies on Ethereum's deposit contract to enforce both limits. If either quota is exceeded, the entire batch reverts and the Depositor Bot can retry with a smaller batch.

#### Top-ups

Modules that support top-ups can fund validators that have already received a seed deposit from Lido, including migrated validators. A top-up can follow a seed deposit in the same block without waiting for validator activation or submitting a consensus-layer proof.

**Key selection and allocation.** The Depositor Bot submits operator IDs, key indices and per-key limits through `DepositGateway`. The router calculates the [deposit budget](#shared-deposit-limit) and passes it to the staking module through `allocateDeposits`.

The module applies the existing allocation rules using its configured [MaxEB](#deposit-settings) to calculate the remaining capacity of each key. It returns the XMSS public keys from storage together with their allocated amounts.

**Deposit execution.** The router checks the allocations against the per-key limits and the deposit budget. It withdraws the total amount from Lido in a single call and sends each positive allocation to Ethereum's deposit contract using `topUp`. Each payment requires only the public key and the amount.

```mermaid
sequenceDiagram
    actor Bot as Depositor Bot
    participant G as DepositGateway
    participant L as Lido
    participant R as StakingRouter
    participant M as Staking module
    participant D as Ethereum<br/>deposit contract

    Bot->>G: topUp(...) via EDF
    G->>R: topUp(...)
    R->>L: getDepositableEther()
    L-->>R: Available ETH
    R->>R: Calculate deposit budget
    R->>M: allocateDeposits(budget, ...)
    M->>M: Check eligibility and allocate ETH
    M-->>R: XMSS public keys and allocations
    R->>R: Validate allocations
    R->>R: Deduct batch amount from allowance
    R->>L: withdrawDepositableEther(totalAmount, 0)
    L->>R: receiveDepositableEther()
    loop Each positive allocation
        R->>D: topUp(pubkey, amountGwei) with allocated ETH
        D->>D: Check that the key is occupied
    end
```

### Off-chain components

**Key upload tools.** The CSM and Curated Module widgets must support XMSS public keys, VRF roots and proofs of possession. They retrieve the module's deposit settings from `StakingRouter` and prepare the [new upload format](#key-upload-and-preregistration).

**Depositor Bot.** The bot submits both seed deposits and top-ups to `DepositGateway` through its EDF delegation contract. It no longer needs to collect guardian signatures, verify seed deposit signatures or check for deposit front-running.

When planning deposits, the bot uses the module allocation from `getDepositAllocations` and the remaining allowance from `getDepositLimitFullInfo`. It continues to prioritize seed deposits over top-ups. For top-ups, the bot uses the module's configured MaxEB when calculating per-key limits.

The bot simulates each batch and submits it through a private relay that excludes reverting transactions. If Ethereum's deposit limits prevent execution, the bot can reduce the batch size and retry.

**DSM retirement.** The Council Daemon and Data Bus are no longer required for Lido Core deposits. The protocol retires the off-chain guardian committee and stops processing DSM messages, including deposit approvals, emergency pauses and unvetting requests.

## Rationale

**Why preregister keys at upload?** Preregistration lets staking modules reject invalid or duplicate keys before they enter the deposit queue. Lido can then fund validators as ETH becomes available, without storing large XMSS signatures on-chain or relying on an off-chain service to retrieve them.

**Why introduce a separate deposit gateway?** A dedicated gateway keeps access control and emergency pauses separate from deposit execution. The DAO can change how deposits are authorized by replacing the gateway without upgrading `StakingRouter` or the staking modules.

**Why keep deposits permissioned?** Ethereum's deposit contract protects against deposit front-running, but the depositor still makes decisions that affect stake distribution. It chooses which module receives deposits first and sets per-key top-up limits using consensus-layer data that staking modules may not have. The DAO delegates these decisions to the Depositor Bot.

**Why use a shared deposit limit?** The DSM relied on per-module limits and delays to give guardians time to detect front-running. With this risk addressed by Ethereum, Lido can use a single replenishing allowance to limit the amount of ETH deposited before an emergency pause takes effect.

`StakingRouter` already calculates the amount of ETH to withdraw from Lido. Enforcing the limit there allows the protocol to account for actual deposits across all modules and preserve the remaining allowance when the gateway is replaced.

**Why fund a key that someone else finalized?** External funding changes neither the withdrawal address nor the operator associated with the key. Waiting for the operator to remove the key could block the deposit queue. Allowing anyone to remove it would let a third party disqualify valid keys by making small deposits. Funding the key through a top-up avoids both problems.

## Security Considerations

**Key upload front-running.** Anyone who observes a pending key upload in the public mempool can copy the registration data and preregister the key directly with Ethereum's deposit contract. Another eligible node operator can also front-run the upload through a staking module, assuming responsibility for a validator they cannot operate and risking the associated penalties.

In both cases, the original operator must replace the affected key. Operators should submit key uploads through a private mempool to reduce this risk.

**VRF root.** A valid registration signature does not guarantee that the operator can produce VRF proofs. An incorrect VRF root can prevent the validator from producing valid RANDAO reveals.

**External funding.** Anyone can fund a preregistered validator before Lido does. This does not change the withdrawal address or MaxEB. Once Lido makes its seed deposit, the external contribution is effectively a donation to the protocol and is accounted for as additional rewards.

**Deposit quota front-running.** A third party can exhaust Ethereum's remaining deposit or top-up capacity in a block, causing the Depositor Bot's transaction to revert. The bot should use a private relay that excludes reverting transactions to avoid unnecessary gas costs.

**Depositor failure or compromise.** An unavailable Depositor Bot stops both deposit operations. A compromised bot can influence stake distribution and submit incorrect top-up limits, but cannot supply arbitrary public keys or redirect withdrawals. The designated pauser can suspend deposits through `CircuitBreaker`, and the EDF delegation contract owner can revoke the compromised delegate immediately.

**Exposure before a pause.** With a maximum allowance of `C` ETH and a refill of `R` ETH every `F` seconds, the protocol can deposit at most `C + ceil(T / F) × R` ETH over `T` seconds, assuming unchanged settings.

The DAO should choose these parameters based on the expected incident response time. The allowance continues to replenish during a pause.

**Monitoring.** Monitoring should track deposit activity, the remaining allowance and the availability of the Depositor Bot. It should also reconcile ETH withdrawn from the Lido buffer with deposits accepted by Ethereum and balances credited on the consensus layer.

## Upgradability

All existing upgradeable contracts retain their proxy addresses and upgrade permissions. They use `OssifiableProxy`, except for `WithdrawalVault`, which uses `WithdrawalsManagerProxy`.

| Contract | Change |
| --- | --- |
| `DepositGateway` | New non-upgradeable contract replacing the DSM. |
| `StakingRouter` | New implementation supporting Ethereum's new deposit contract and the shared deposit limit. |
| `CSModule` (both `0x01` and `0x02` instances) and `CuratedModule` | New implementations supporting XMSS keys and preregistration, with MaxEB initialized separately for each module. |
| `ConsolidationGateway` | New non-upgradeable deployment without the DSM pause check, preserving existing permissions and rate limit parameters. |
| `LidoLocator` | New implementation referencing the new deposit and consolidation gateways. |
| `ConsolidationBus` and `WithdrawalVault` | New implementations to update the immutable `ConsolidationGateway` address. |

The upgrade must be executed atomically to preserve compatibility between `LidoLocator`, `StakingRouter` and the staking modules. The module upgrades must be finalized before the router upgrade so that the router can validate their MaxEB settings.

**Access control changes.** The upgrade introduces the following changes to protocol permissions.

- Revoke `STAKING_MODULE_UNVETTING_ROLE` from the DSM and `MANAGE_WITHDRAWAL_CREDENTIALS_ROLE` from all remaining holders on `StakingRouter`.
- Grant `DEPOSIT_LIMIT_MANAGER_ROLE` on `StakingRouter` to the DAO Agent and configure the [shared deposit limit](#shared-deposit-limit).
- Configure the [DepositGateway roles](#depositgateway) and register its pauser in `CircuitBreaker`.
- Transfer the `CircuitBreaker` pauser assignment from the old `ConsolidationGateway` to its replacement.

The upgrade must preserve any active emergency pauses.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
