---
lip: 42
title: Curated Module v2 Phase 2. ValMart
status: draft
author: Dmitry Gusakov (@dgusakov), Sergey Khomutinin (@skhomuti), Dmitry Chernukhin (@madlabman), Vladimir Gorkavenko (@vgorkavenko)
discussions-to: TBD
created: 2026-08-26
---

# LIP-42. Curated Module v2 Phase 2. ValMart

## Simple Summary

[Curated Module v2](./lip-33.md) (CMv2) has laid the foundation for the next phase of the Lido protocol's evolution. The stake allocation mechanism in CMv2 already supports weight-based stake allocation. The missing piece is the way for the Node Operators to influence their stake allocation weight. CMv2 Phase 2 closes this gap with the introduction of the Validator Market (ValMart). The ability to set custom fee values, increase the bonding ratio, lock LDO tokens, and the Node Operator strike system are key components of ValMart. Node Operators can increase their stake allocation weight by offering more favorable conditions to the Lido protocol. At the same time, CMC, the party responsible for overseeing the Curated Module, will have the ability to issue Node Operator Strikes in case of underperformance or other violations of the standard node operator protocols (SNOPs), consequently reducing the stake allocation weight of the Node Operator. The combination of these mechanisms aims to foster a competitive landscape that encourages Node Operators to optimize their service offerings and maintain high performance standards for the Lido protocol.

Alongside ValMart, several technical and operational improvements are proposed for both CMv2 and CSM.

## Motivation

Since the very inception of the Lido protocol, the Node Operators have been the backbone of its operations. Their performance and reliability directly impact the protocol's efficiency and security. However, the current system lacks a mechanism for Node Operators to actively influence their stake allocation weight based on their performance and offerings. This limitation has led to a level playing field with even stake distribution and minimal differentiation based on performance, where Node Operators have little incentive to innovate or improve their services.  

ValMart is aimed at improving both protocol economics and the overall performance of the Lido network by creating a competitive environment for Node Operators, incentivizing them to offer better conditions and maintain high standards of operation.

## Introduction

This LIP covers the new contracts and flows that ValMart adds to CMv2, as well as other improvements to CSM and CMv2 not directly related to ValMart. The contract architecture, flows, permissions, upgradability, and security considerations remain as described in [LIP-33](./lip-33.md) unless stated otherwise.

## Specification

- [Project repo](https://github.com/lidofinance/staking-modules)
- Written in [Solidity 0.8.33](https://github.com/ethereum/solidity/tree/v0.8.33)
- Developed in [Foundry](https://github.com/foundry-rs/foundry)

> The terms validator, key, validator key, and deposit data are used interchangeably in this document.

### ValMart

The general architecture of CMv2 is covered in [LIP-33](./lip-33.md). This section covers only what ValMart changes or adds.

![ValMart Architecture](./assets/lip-42/valmart.png)

All ValMart features below apply to CMv2 only.

#### Weight Boost Providers

Weight boost providers are the key component of ValMart's architecture. Each provider determines a weight multiplier for every Node Operator based on a single factor, such as the bonding ratio or the amount of locked LDO. MetaRegistry combines these multipliers into the Node Operator's total stake allocation weight.

##### Weight Calculation Mechanism

The total weight of a Node Operator is the product of its base weight, its share in the Node Operator Group, and two combined weight multipliers:

$$
TotalWeight_{NO} = BaseWeight_{Type} \times Share_{NO} \times M_{NO} \times M_{Group}
$$

$BaseWeight_{Type}$ is the weight of the Node Operator's type. $Share_{NO}$ is the Node Operator's share in its Node Operator Group as defined in [LIP-33](./lip-33.md#sub-node-operator-weights).

In the multipliers below, $M_i(k)$ is the weight multiplier returned by provider $i$ for Node Operator $k$.

$M_{NO}$ combines the providers in `PerNodeOperator` mode, each applied to the Node Operator itself:

$$
M_{NO} = \prod_{i \in PerNodeOperator} M_i(NO)
$$

$M_{Group}$ combines the providers in `MaxPerGroup` mode. Each of them contributes the largest multiplier it returns across the Node Operators of the group, so every Node Operator in the group gets the same $M_{Group}$:

$$
M_{Group} = \prod_{j \in MaxPerGroup} \max_{k \in Group} M_j(k)
$$

Every Node Operator in the group counts towards the maximum, including one whose total weight is zero because of a zero base weight, a zero share, or a zero multiplier from another provider.

MetaRegistry triggers a recalculation of this total weight under two scenarios:

- Provider-driven changes: A provider notifies MetaRegistry of a change (e.g., a change in bonding ratio or LDO lock status).
- Base-weight changes: A change to the Node Operator's base weight (e.g., a change in Node Operator type).

In either case, MetaRegistry fetches the most recent multipliers from all active providers to ensure an accurate total weight.

##### Adding and Removing Weight Boost Providers

The DAO adds weight boost providers to `MetaRegistry` via `addWeightBoostProvider(address provider, WeightBoostProviderMode mode)` and removes them via `removeWeightBoostProvider(address provider)`, using `DEFAULT_ADMIN_ROLE`. Once a provider is removed, its multipliers are no longer used in weight calculations.

Each provider is registered in one of two modes:

- `PerNodeOperator` - the multiplier returned by the provider for the Node Operator is applied to this Node Operator only.
- `MaxPerGroup` - the largest multiplier returned by the provider across all Node Operators in the Node Operator Group is applied to every Node Operator in the group (see [LDO Lock Provider](#ldo-lock-provider-erc20lockboostprovidersol)).

Adding or removing a provider, or changing a provider's multiplier configuration, affects the weights of all Node Operators and requires a full recalculation. Until the recalculation is completed via the permissionless `batchDepositInfoUpdate` method on `CuratedModule`, CMv2 accepts no initial deposits or top-ups.

#### LDO Lock Provider (`ERC20LockBoostProvider.sol`)

![LDO Lock](./assets/lip-42/ldo_lock.png)

Node Operators can lock their LDO tokens to show alignment with the protocol's long-term interests.

Depositing LDO starts a lock period during which the tokens cannot be withdrawn. Additional deposits restart the lock period. Once the lock period ends, the tokens can be unlocked and withdrawn by the Node Operator. Withdrawals do not restart the lock period. If the Node Operator has no active and depositable keys and is not part of a Node Operator Group, the lock period is ignored, and LDO tokens can be withdrawn immediately.

The DAO sets the lock period duration via `DEFAULT_ADMIN_ROLE`.

Deposited LDO tokens are held in the Node Operator's vault (`LidoGovernanceLockVault.sol`), created upon the first deposit, and can be used in the protocol's governance. The vault supports delegation in both Aragon Voting and Snapshot, as well as voting on Aragon proposals directly.

Unlike other providers, which boost the weight of a single Node Operator, the LDO Lock Provider boosts the weight of every Node Operator in the Node Operator Group the Node Operator belongs to. An LDO lock has no direct effect on a particular Node Operator in the group. Instead, it shows that the group owner as a whole is aligned with the goals and values of the Lido DAO. If several Node Operators in the same group get a boost from the LDO Lock Provider, only the largest boost is used, so boosts from the same provider do not stack.

The weight multiplier depends on the amount of LDO tokens the Node Operator has deposited to the vault. Multiplier values are set for ranges of LDO amounts. The DAO sets the number of ranges and the corresponding multipliers via `DEFAULT_ADMIN_ROLE`.

Example:

| LDO Amount Deposited      | Weight Multiplier |
|---------------------------|-------------------|
| Less than X LDO           | 1x                |
| From X to less than Y LDO | Mx                |
| From Y LDO and above      | Nx                |

It is assumed that 0 < X < Y and 1 < M < N.

#### Additional Bond Provider (`AdditionalBondRegistry.sol`)

![Additional bond](./assets/lip-42/additional_bond.png)

Node Operators can increase the bonding ratio of their validators to improve bond coverage and protocol security.

The bonding ratio is the multiplier applied to the base bond requirements of the Node Operator's bond curve. Increasing it means that the Node Operator needs more bond for its uploaded and future validator keys. The default bonding ratio is 1x, which means the default bond requirements apply.

Node Operators can increase their bonding ratio at any time, as long as they have enough bond to cover it. The increased bonding ratio is applied immediately, reflected in the `Accounting` contract, and raises the stake allocation weight right away.

Decreasing the bonding ratio comes with a cooldown period. Once a decrease is requested, the stake allocation weight drops immediately, while the bonding ratio stays the same until the cooldown period ends. After that, the Node Operator has to submit another transaction to apply the reduced bonding ratio in the `Accounting` contract. This way, Node Operators cannot reduce their bonding ratio and withdraw bond right after a detected slashing or a low performance incident.

The DAO sets the cooldown duration via `DEFAULT_ADMIN_ROLE`.

The Additional Bond Provider is granted `SET_BOND_CURVE_MULTIPLIER_ROLE` on the `Accounting` contract.

The weight multiplier depends on the bonding ratio the Node Operator has set or requested. Multiplier values are set for ranges of bonding ratios. The DAO sets the number of ranges and the corresponding multipliers via `DEFAULT_ADMIN_ROLE`.

Example:

| Bonding Ratio              | Weight Multiplier |
|----------------------------|-------------------|
| From 1x to less than Qx    | 1x                |
| From Qx to less than Rx    | Mx                |
| From Rx and above          | Nx                |

It is assumed that 1 ≤ Q < R and 1 < M < N.

#### Custom Fee Provider (`CustomFeeRegistry.sol`)

![Custom fee](./assets/lip-42/custom_fee.png)

Node Operators can set a custom fee they are willing to operate at. Lower fees increase the Lido DAO's revenue. Hence, a lower fee, relative to the default fee for the Node Operator type, results in a higher stake allocation weight.

The fee discount does not change the module fee minted by `StakingRouter` and hence does not affect stETH holders. The part of the Node Operator's rewards forgone due to the discount is not distributed to the Node Operator. Instead, `FeeDistributor` transfers it to the Lido DAO treasury as a part of the rebate (see `rebateRecipient`), the same way as the rewards not distributed due to the variable Node Operator reward share.

The custom fee is set as a percentage discount from the default fee for the Node Operator type. For example, a 10% discount turns a 5% default fee into a 4.5% custom fee, and a 3% default fee into a 2.7% one. The bigger the discount, the higher the Node Operator's stake allocation weight.

Node Operators can increase their fee discount at any time, which will immediately affect their stake allocation weight, and the effective fee will be used at the next Oracle report.

Decreasing the fee discount comes with a cooldown period. Once a decrease is requested, the stake allocation weight drops immediately, while the effective fee stays the same until the cooldown period ends. After that, the Node Operator has to submit another transaction to apply the reduced fee discount. Fees take effect as of Oracle reports (currently every 14 days), so without the cooldown, Node Operators could reduce their fee discount right away and gain an unfair advantage in stake allocation.

The DAO sets the cooldown duration via `DEFAULT_ADMIN_ROLE`.

`CM Oracle` uses the fee discounts active as of the report's `refSlot`. Hence, the discount reduction cooldown should be at least as long as the interval between Oracle reports. Otherwise, Node Operators could bypass the cooldown by timing their discount reductions around Oracle reports.

The weight multiplier depends on the fee discount the Node Operator has set or requested. Multiplier values are set for ranges of fee discounts. The DAO sets the number of ranges and the corresponding multipliers via `DEFAULT_ADMIN_ROLE`.

Example:

| Fee Discount          | Weight Multiplier |
|-----------------------|-------------------|
| From 0% to Q%         | 1x                |
| From (Q+1)% to R%     | Mx                |
| From (R+1)% and above | Nx                |

It is assumed that 0 < Q < R, 1 < M < N, and Q and R are integers.

#### Node Operator Strikes Provider (`NodeOperatorStrikes.sol`)

![Node Operator Strikes](./assets/lip-42/strikes.png)

Poor performance, violations of the standard node operator protocols (SNOPs), and other misbehaviour by Node Operators should be reflected in their stake allocation weight. The Node Operator Strikes Provider serves this purpose. Its weight multipliers are below 1 and decrease as the number of active strikes grows, so more strikes mean a lower total stake allocation weight.

The overseeing party (likely CMC – Curated Module Committee) can issue strikes to Node Operators and remove issued strikes via `STRIKES_COMMITTEE_ROLE`. Each strike is an independent record with a category, a description, and a lifetime. The category and description explain the strike, while the lifetime sets the minimum time the strike affects the Node Operator's stake allocation weight, unless the overseeing party removes it earlier.

Expired strikes are not removed automatically and keep affecting the stake allocation weight until removed. Once a strike has expired, anyone (typically the Node Operator) can remove all expired strikes of the Node Operator in one transaction via the permissionless `removeExpiredStrikes` method, which restores the stake allocation weight.

The weight multiplier depends on the number of active strikes the Node Operator has. Multiplier values are set for ranges of strike counts. The DAO sets the number of ranges and the corresponding multipliers via `DEFAULT_ADMIN_ROLE`.

Example:

| Active Strikes     | Weight Multiplier |
|--------------------|-------------------|
| From 0 to Q        | 1x                |
| From Q+1 to R      | Mx                |
| From R+1 and above | Nx                |

It is assumed that 0 ≤ Q < R and 1 > M > N ≥ 0. A multiplier of 0 excludes the Node Operator from stake allocation.

### Non-ValMart changes

#### Transition from Easy Track-settled to immediate automatic slashing penalties

> This feature applies to both CMv2 and CSM.

Since the [LIP-33](./lip-33.md) implementation, slashing penalties in CMv2 and CSM are [applied via Easy Track motions](./lip-33.md#slashed-validators) started by CMC and CSMC respectively. This approach gives the most precise slashing penalty, but it adds delays and operational overhead.

![Slashing Penalties](./assets/lip-42/slashing.png)

It is proposed to replace the Easy Track-based slashing penalties with an immediate automatic penalty. Once a validator is marked as slashed on CL, anyone can deliver a proof of it to the staking module. Upon delivery, a fixed penalty is applied immediately, so stETH holders are compensated for the approximate projected losses in time. Upon delivery, the validator is also considered withdrawn: any recorded strikes ejection penalty is applied together with the fixed penalty, and the validator's stake is removed from the Node Operator's and module's balances. No further withdrawal report is expected for a slashed validator. The base value for the penalty is a new parameter in the `ParametersRegistry` contract, set per Node Operator type upon contract deployment, and the DAO can change it later. To penalize fairly, the base penalty is scaled by the tracked balance of the validator, `32 ETH + keyAllocatedBalance`.

The base penalty is calibrated to cover the direct losses of an isolated slashing and the missed rewards until the validator becomes withdrawable under normal exit queue conditions, using a `2048 ETH` validator as a reference, and is scaled linearly to the tracked balance of the slashed validator. The parameter holds the penalty for a `32 ETH` validator, so a `2048 ETH` validator pays 64 times this value. Additional losses, such as correlation penalties or missed rewards due to a longer withdrawal delay, are expected to be reported in a form of a [General Delayed Penalty](./lip-33.md#general-penalty-with-confirmation) if needed. Since the settlement of the General Delayed Penalty is Easy Track gated, the trust assumptions for these additional losses remain unchanged compared to the LIP-33 approach. The fixed penalty itself, in turn, is applied automatically upon a permissionless proof without an Easy Track motion, and is bounded by the DAO-set parameter.

To give CMC and CSMC enough time to determine and report additional losses, the Node Operator cannot claim any excess bond, including staking rewards and fee split payouts, until 14 days after the slashed validator's `withdrawable_epoch` or after the report, whichever is later. If several slashed validators are reported for the same Node Operator, the latest of these deadlines applies, so a later report can extend the restriction but never shorten it.

In CMv2, while bond claims are blocked, the Node Operator is also excluded from top-up allocation. Otherwise, removing the slashed validator's stake from the Node Operator's balance would increase its allocation imbalance and direct top-ups to the Node Operator that was just slashed. Initial `32 ETH` deposits are not affected, since their impact on stake allocation is minimal.

The new system also lets both CMv2 and CSM enforce the fixed part of the slashing penalty even without the committees, so both modules depend less on committee action for timely penalties than with the Easy Track-based approach. Additional losses still require CMC or CSMC to report a General Delayed Penalty.

#### Late Exit Penalty Deprecation

> This feature applies to both CMv2 and CSM.

[LIP-38](./lip-38.md) introduces a new approach to validator exits and partial withdrawals. After LIP-38, exits are performed via [EIP-7002](https://eips.ethereum.org/EIPS/eip-7002) and require no action from the Node Operator. Hence, the late exit penalty mechanism becomes obsolete and is removed.

The following methods and flows are removed:
- `BaseModule.sol`
    - `reportValidatorExitDelay` – method for reporting delayed validator exits.
    - `onValidatorExitTriggered` – hook that notifies the module about the paid Triggerable Withdrawal (TW) fee.
- `ExitPenalties.sol`
    - `processExitDelayReport`
    - `processTriggeredExit`
    - `isValidatorExitDelayPenaltyApplicable`

After LIP-42, the sole responsibility of `ExitPenalties.sol` is to handle validator strike ejection penalties.

Late exit penalties and exit request fees recorded before the upgrade but not yet charged are waived.

#### Double strikes for severe underperformance

> This feature applies to both CMv2 and CSM.

Under [LIP-33](./lip-33.md#validator-ejection-due-to-strikes), the Performance Oracle gives a validator one strike for each frame in which its performance is below the performance threshold, and the validator can be ejected once its strikes reach the strikes threshold. A validator that is offline most of the time is therefore ejected no sooner than one that falls just below the threshold.

To eject such validators earlier, the Performance Oracle gives a validator two strikes for a frame instead of one if, in addition, its attestation performance in that frame is below the double strike threshold. The double strike threshold is a new parameter in `ParametersRegistry`, set per Node Operator type like the other performance parameters. Only attestations are taken into account, since they reflect the validator's liveness. Double strikes apply only to validators that were active during the whole frame.

#### New balance tracking mechanism for CMv2

> This feature applies to CMv2 only. CSM keeps the mechanism covered in [LIP-33](./lip-33.md).

Partial withdrawals introduced in [LIP-38](./lip-38.md) make the current ever-increasing per-validator balance accounting insufficient. CMv2 needs a new balance tracking mechanism that supports balance decreases.

The solution is a balance checkpoint system. `keyConfirmedBalance` is deprecated, and a new `lastBalanceCheckpoint` record is introduced for each key. It holds the slot of the last synced balance and the index of the last reported partial withdrawal. `keyAllocatedBalance` is now updated according to the following rules:

- Top-up allocations increase `keyAllocatedBalance` immediately without updating `lastBalanceCheckpoint`, since it takes time for the deposit to be applied on CL.
- A balance proof from CL can only increase `keyAllocatedBalance`, and it updates `lastBalanceCheckpoint.slot`. Proofs with a balance that is not above the tracked one are rejected and do not affect the checkpoint.
- A partial withdrawal proof sets `keyAllocatedBalance` to the validator's balance in a recent block. A decrease is accepted only if the withdrawal happened after `lastBalanceCheckpoint.slot` and its index is above the index of the last reported partial withdrawal. The proof then updates `lastBalanceCheckpoint.slot` to be equal to the recent slot and records the index of the withdrawal.
- Proofs for validators marked as withdrawn or slashed are rejected.

Balance increases due to incoming consolidations are reported with ordinary balance proofs.

Outgoing consolidations and full withdrawals are terminal events in the validator lifecycle. Once one is reported, the current `keyAllocatedBalance + 32 ETH` is subtracted from the operator's and module's balances, and `keyAllocatedBalance` receives no further updates.

More details are in a [separate document](https://hackmd.io/@lido/new-balance-tracking-for-cmv2).

#### Updated `CuratedVerifier` contract to support partial withdrawals and new balance tracking mechanism

> This feature applies to CMv2 only. CSM keeps the version of `Verifier` covered in [LIP-33](./lip-33.md).

LIP-33 introduced `CuratedVerifier` for CMv2. LIP-42 changes it as follows:

##### `processSlashedProof`

This method is identical to the LIP-33 version.

##### `processWithdrawnProof`

This method is identical to the LIP-33 version, except that the exit balance is no longer derived from the deprecated `keyConfirmedBalance`. As before, a withdrawal balance deficit is not penalized automatically and is left to CMC (see [LIP-33](./lip-33.md#withdrawal-reporting-1)).

##### `processBalanceProof`

This method is similar to the LIP-33 version. The only difference is that it now updates `keyAllocatedBalance` and `lastBalanceCheckpoint.slot` on `CuratedModule` to the new balance and the proof slot.

##### `processPartialWithdrawalProof`

Reports partial withdrawals from CL. The withdrawal is proven in its own block, the validator and its balance in a recent block. A withdrawal is considered partial if, in the recent block:

- the validator's `withdrawable_epoch` is ahead of the epoch of the block;
- `BeaconState.balances[validatorIndex]` is below `MAX_EFFECTIVE_BALANCE`;
- the validator is not slashed.

Once a partial withdrawal is reported, `keyAllocatedBalance` is updated to the validator balance as of the resent slot used, and `lastBalanceCheckpoint.slot` is set to the slot of the recent slot.

##### `processHistoricalPartialWithdrawalProof`

This method is a version of `processPartialWithdrawalProof` for historical proofs. It allows reporting partial withdrawals that happened in the past.

##### Note on the historical versions of methods

The only historical method is `processHistoricalPartialWithdrawalProof`. Other methods do not need historical versions for these reasons:

- `processSlashedProof` – once slashed, a validator stays slashed forever, so any later state of the validator can be used.
- `processWithdrawnProof` – once `withdrawable_epoch` is set for a validator, it is certain that the validator will eventually be withdrawn, so any later state of the validator can be used.
- `processBalanceProof` – `CuratedModule` accepts balance reports with an increased balance for any slot newer than `lastBalanceCheckpoint.slot` and has no high-water mark mechanism, so historical versions are unnecessary.

#### Proof-based exit accounting

> This feature applies to both CMv2 and CSM (0x01 and 0x02).

The exited validator counters stored in the modules (`totalExitedKeys` and `totalExitedValidators`) are currently delivered by the Accounting Oracle via `updateExitedValidatorsCount` and are not used in the modules' internal accounting. The modules only recognize that a validator has left the active set upon the withdrawal report, although the exit is visible on CL long before the withdrawal is swept.

It is proposed to replace the Oracle-delivered exited counters with proof-based exit accounting. Once an exit is initiated for a validator on CL (`exit_epoch != FAR_FUTURE_EPOCH`), anyone can deliver a proof of it to the staking module via the `Verifier` contracts. A new method is added to both `CuratedVerifier` for CMv2 and `Verifier` for CSM, and it calls a new `reportValidatorExited` method on the module. Upon delivery, the following changes apply:

- The key is marked as exited. To support this, the per-key `isValidatorWithdrawn` flag is replaced by a storage-compatible `keyStatus` field (`NONE`, `WITHDRAWN`, `EXITED`). A withdrawal report still counts the exit if no exit proof was delivered before it.
- The `totalExitedKeys` and `totalExitedValidators` counters are increased. `updateExitedValidatorsCount` and `unsafeUpdateValidatorsCount`, called by `StakingRouter`, become no-ops, so neither the Oracle nor the DAO correction path can overwrite the proof-based values. Both methods remain part of the `IStakingModule` interface, and correcting the exited validators count stored in `StakingRouter` works as before. During the upgrade, the counters are seeded from the withdrawn ones for all module instances, including the legacy 0x01 CSM. Exit proofs are expected to be delivered for all these instances. For the legacy CSM, the proof delay is negligible, since 0x01 validators are swept shortly after the exit.
- The stake and the extra balance of the key are subtracted from the operator's and module's balances upon the exit report instead of the withdrawal report.

Keys marked as exited cannot receive new top-ups: the per-key top-up limits are zeroed for keys with `keyStatus != NONE`, so a key delivered by `StakingRouter` after its exit was proven receives no allocation. In CSM, the zeroed limit also lets the next depositor pass remove the exited key's item from the top-up queue. Until then, the item takes up a queue slot and can temporarily throttle initial deposits.

Target limits, including the forced target limit applied to Node Operators with unbonded keys, count active keys as `totalDepositedKeys - totalExitedKeys`. Hence, exited keys stop counting towards the target limit upon the exit report instead of the withdrawal report.

As with other proofs of irreversible validator states, the new method needs no historical version: once `exit_epoch` is set for a validator, it cannot be unset, so any later state of the validator can be used.

If an exit proof is missing or delayed, the module falls back to the current behaviour: the key is counted as active until the withdrawal report. Hence, the change cannot make the accounting worse than it is today.

#### Exit-aware top-up allocation for CMv2

> This feature applies to CMv2 only. 0x02 CSM distributes top-ups strictly following its top-up queue, but exposes the `getTopUpCapacity` view to `StakingRouter` as well.

The top-up capacity of CMv2 and its Node Operators is currently calculated over `totalDepositedKeys - totalWithdrawnKeys` keys. A validator that has initiated an exit should not receive top-ups, yet it is removed from the capacity only once the withdrawal proof is delivered.

It is proposed to calculate the top-up capacity over `totalDepositedKeys - totalExitedKeys` keys, using the proof-based exit accounting described above, both at the module level and for each Node Operator in the allocation algorithm. The operator-level top-up shares become tighter as well: the stake of an exited key is subtracted from the operator's balance upon the exit report, so Node Operators with exiting validators stop attracting top-up ETH they cannot place.

A new `getTopUpCapacity` view exposes the module capacity to `StakingRouter` for top-up allocation in place of the current `activeCount`-based estimate. The view returns an amount of ether, since a number of keys also covers the keys that are already topped up and the Node Operators that receive no top-ups. The capacity is `2016 ETH` (`2048 ETH - 32 ETH`) for each non-exited key, minus the `keyAllocatedBalance` of these keys. It is an upper bound: a single top-up can still place less because of the keys and limits passed by `StakingRouter` and the allocation rules of the module.

In CMv2, the capacity of the Node Operators skipped by the top-up allocation is subtracted from the module capacity. A Node Operator is skipped if at least one of the following holds:

- its top-up allocation is disabled via the top-up allocation switch;
- its bond claims are blocked after a slashing (see [Transition from Easy Track-settled to immediate automatic slashing penalties](#transition-from-easy-track-settled-to-immediate-automatic-slashing-penalties));
- it has a target limit set, and the number of its non-exited keys is above the limit;
- its stake allocation weight is zero;
- its capacity is below the top-up step of `2 ETH`.

The capacity of a skipped Node Operator is stored and updated on every change of its keys, balances, limits, weight or top-up allocation switch. The end of the bond claim restriction is not such a change, so the Node Operator stays skipped until its next update, which anyone can trigger via the `updateDepositInfo` method on `CuratedModule`. While a full recalculation of the weights is in progress (see [Adding and Removing Weight Boost Providers](#adding-and-removing-weight-boost-providers)), the CMv2 view returns zero.

In 0x02 CSM, the capacity is also capped at `2016 ETH` for each key in the top-up queue, since only the queued keys are topped up.

If an exit proof is missing or delayed, the module falls back to the current behaviour: capacity is freed upon the withdrawal report. Hence, the change cannot make the allocation worse than it is today.

The [top-up allocation switch](./lip-33.md#top-up-allocation-switch) introduced in LIP-33 is kept. Exit-aware top-up capacity removes the need for the switch for exited validators, but the switch is still useful when a Node Operator is offboarded or has an infrastructure incident. It allows a Node Operator to stop receiving top-ups, while CMC decides when top-up allocation can resume.

#### Intra-module consolidations for CMv2

> This feature applies to CMv2 only. CSM does not support validator consolidations.

Events such as a compromise of a Node Operator's infrastructure, acquisitions, or a business closing down are increasingly common and require moving stake between Node Operators. Moving stake by exiting validators and depositing new ones leads to missed rewards. The most common case is splitting the stake of a single Node Operator among several Node Operators. Intra-module consolidations within CMv2 handle such moves without costly exits and new deposits.

A new `ConsolidationController` contract manages intra-module consolidations within CMv2. CMC can allow or disallow a particular Node Operator to submit consolidation batches; by default, all Node Operators are disallowed. In a batch, the source validators belong to this Node Operator, and the target validators are CMv2 validators of the same or other Node Operators. Only the Node Operator Owner (see the `getNodeOperatorOwner` method on `BaseModule.sol`) can submit consolidation batches. The Node Operator Owner can also authorize an additional address to submit batches on its behalf. Submitted batches are validated and forwarded to [`ConsolidationBus`](./lip-35.md#consolidation-message-bus) for scheduling and execution. Upon submission, `ConsolidationController` checks that:

- the source Node Operator is allowed by CMC to submit consolidation batches;
- the batch is submitted by the source Node Operator Owner or the address it authorized;
- the source keys belong to the source Node Operator;
- the target keys belong to CMv2 Node Operators;
- all keys involved were deposited by Lido.

`ConsolidationController` works similarly to [`ConsolidationMigrator`](./lip-35.md#consolidation-migrator) introduced in LIP-35, but for consolidations within CMv2.

### Off-chain tooling

The features above affect the following off-chain tools described in LIP-33 (for [CSM](./lip-33.md#off-chain-tools-for-csm) and [CM](./lip-33.md#off-chain-tools-for-cm)).

#### Prover bot (`CSM Bot` and `CM Bot`)

- The prover bot delivers exit proofs once a validator's exit is initiated on CL, for all module instances, including the legacy 0x01 CSM ([Proof-based exit accounting](#proof-based-exit-accounting)).
- The CM instance of the prover bot delivers partial withdrawal proofs, including historical ones, through the dedicated `CuratedVerifier` contract and follows the new rules for balance proofs ([New balance tracking mechanism for CMv2](#new-balance-tracking-mechanism-for-cmv2)).

#### Performance Oracle (`CSM Oracle` and `CM Oracle`)

- `CSM Oracle` and `CM Oracle` give double strikes based on the double strike threshold from `ParametersRegistry` ([Double strikes for severe underperformance](#double-strikes-for-severe-underperformance)).
- `CM Oracle` applies each Node Operator's fee discount from `CustomFeeRegistry` as of the report's `refSlot` and counts the forgone rewards towards the rebate ([Custom Fee Provider](#custom-fee-provider-customfeeregistrysol)).

#### Depositor bot

- No changes are needed. The bot is still expected to run its own checks before a top-up: it skips slashed and exiting validators and takes each Node Operator's top-up budget from CMv2, which leaves out Node Operators that cannot receive top-ups.

### Upgradability

`ERC20LockBoostProvider.sol`, `AdditionalBondRegistry.sol`, `CustomFeeRegistry.sol`, and `NodeOperatorStrikes.sol` are upgradable via [OssifiableProxy](https://github.com/lidofinance/staking-modules/blob/main/src/lib/proxy/OssifiableProxy.sol) contracts.

`ConsolidationController.sol` is not upgradable.

Instances of `LidoGovernanceLockVault.sol` are deployed via [BeaconProxy](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.4.0/contracts/proxy/beacon/BeaconProxy.sol) and share the same DAO-controlled [Beacon](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.4.0/contracts/proxy/beacon/UpgradeableBeacon.sol).

### Security Considerations

#### Blocking deposits to a Node Operator via strikes

CMC can block a Node Operator from receiving deposits by issuing an excessive number of strikes. Since the stake allocation weight also determines the Node Operator's target stake, excessive strikes also raise the exit priority of the Node Operator's validators when withdrawal demand is covered (see [LIP-38](./lip-38.md#phase-1--cover-withdrawal-queue-demand)). This risk is accepted. CMC is expected to issue strikes only within its mandate.

#### Stake allocation weight manipulation via cancelled requests

A Node Operator can request a bonding ratio decrease or a fee discount decrease, which lowers its stake allocation weight immediately. The Node Operator can later cancel the request via `cancelCurveMultiplierReduction` or `cancelFeeShareDiscountCut`, which restores the weight immediately. Repeating this can cause excess stake movement: the lowered weight reduces the Node Operator's target stake and raises the exit priority of its validators (see [LIP-38](./lip-38.md#phase-1--cover-withdrawal-queue-demand)), while the restored weight directs deposits back to the Node Operator. Since Node Operators in CMv2 are trusted, the cancellation methods are kept for better UX, and Node Operators are expected not to abuse stake allocation this way. In case of abuse, CMC can penalize the Node Operator via the [General Delayed Penalty](./lip-33.md#general-penalty-with-confirmation).

### Known Issues

#### Race condition in `keyAllocatedBalance` updates between top-ups and partial withdrawals

A top-up is recorded immediately but may not be reflected on the consensus layer yet. If a partial withdrawal proof arrives during this window, its checkpoint replaces the tracked balance and temporarily excludes the pending top-up from `keyAllocatedBalance`. A newer proof restores it once the deposit is applied.

The current design accepts a temporary underestimate, which may allow some extra deposits. This is a deliberate choice to avoid a more severe failure. If `lastBalanceCheckpoint.slot` advanced immediately on a top-up, the system would reject valid partial withdrawal proofs, since they would appear to come from an old slot. That would lead to an overestimated allocation, which would restrict user deposits without need.

## Links

- [LIP-33. Community Staking Module v3 and Curated Module v2](https://github.com/lidofinance/lido-improvement-proposals/blob/develop/LIPS/lip-33.md)
- [LIP-29. Community Staking Module v2](https://github.com/lidofinance/lido-improvement-proposals/blob/develop/LIPS/lip-29.md)
- [LIP-26. Community Staking Module](https://github.com/lidofinance/lido-improvement-proposals/blob/develop/LIPS/lip-26.md)
