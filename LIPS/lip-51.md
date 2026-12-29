---
lip: 51
title: "Active Rebalancing"
status: WIP
author: Raman Siamionau (@F4ever), Dmitry Gusakov (@dgusakov), Maksim Kuraian (@mkurayan)
discussions-to: <Create a new thread on https://research.lido.fi/ and drop the link here>
created: 2026-12-24
---

## Simple Summary

This proposal introduces **Active Rebalancing**: a controlled, rate-limited way to move stake away from Curated Module v2 (CMv2) operators above their target share, instead of waiting for deposits and withdrawals to even it out.

It builds on the Withdrawals Oracle introduced in [LIP-38](./lip-38.md) and is planned as a separate release after it.

## Abstract

We propose to add a third phase, **Active Rebalancing**, to the exit-ordering logic of the off-chain Withdrawals Oracle (WO) introduced in [LIP-38](./lip-38.md): additional, rate-limited exits against CMv2 operators whose `currentStake` exceeds their `targetStake`, moving the module toward its target distribution.

**Off-chain**, the new phase runs after the withdrawal-queue demand and the forced validator exits are covered. It is triggered when the deviation from the target distribution exceeds an operator-level or a module-level threshold, and it is bounded by a per-report rate limit and a limit on the ETH in transit across the protocol.

**On-chain**, we add six `ACTIVE_REBALANCING_*` keys to `OracleDaemonConfig` and a new **`ActiveRebalancingConfigManager` contract** that lets the CM Committee (CMC) update them directly.

## Motivation

Today, stake redistribution across Node Operators and modules happens mostly through organic inflows (new deposits) and outflows (withdrawal demand). The two existing levers beyond this flow serve other purposes: the **boosted exit mode** of the operator target limit ([LIP-25](./lip-25.md)) is a measure for offboarding an operator, and the **deposit reserve** ([LIP-35](./lip-35.md)) is a static mechanism for guaranteeing a stable flow of deposits to a dedicated module, as with the CMv2 onboarding. Neither can pull an over-target CMv2 operator back toward its target stake on a controlled schedule. For CMv2 we need a mechanism that can deliberately move the module toward its target distribution while staying compatible with the regular withdrawal and deposit flow. The WO flow introduced in [LIP-38](./lip-38.md) makes such a mechanism natural to express: rebalancing is simply additional, rate-limited exit demand against over-target operators.

## Specification

### Phase 3 — Active rebalancing

This phase applies **only to the CMv2 staking module** and adds exit demand against operators drifting above their target stake, pushing the module back toward its target distribution.

Phase 3 runs after Phase 1 (demand of the withdrawal queue, WQ) and Phase 2 (forced validator exits) of [LIP-38](./lip-38.md#off-chain-oracle-ordering-logic). It reuses their [shared iterator mechanics](./lip-38.md#shared-iterator-mechanics) and shares the per-report exit limit and the cap of 200 records per report with them. Phase 3 is optional and can be switched off (leaving only Phases 1–2).

Phase 3 requests are regular withdrawal request intents, either partial withdrawal requests (PWRs) or full withdrawal requests (FWRs): they are submitted in the same WO report as the requests of Phases 1–2, pass the same on-chain checks, and are executed through the same `TriggerableWithdrawalsBus` queue and `TriggerableWithdrawalsGateway` limits. No changes to the WO, `TriggerableWithdrawalsBus` or `TriggerableWithdrawalsGateway` contracts are required.

**Effect on regular withdrawals.** Rebalancing requests are added last, so they never displace the requests of Phases 1–2 from the same report. Requests of later reports wait behind them in the `TriggerableWithdrawalsBus` queue and in the CL exit churn. This is not expected to slow down the WQ: Phase 1 counts the ETH already requested for rebalancing as income (see [In-flight withdrawals](./lip-38.md#in-flight-withdrawals)), so it covers new WQ demand first. Forced validator exits and exits through the modules' `Ejector` contracts can be delayed. This is accepted and bounded by the [ETH-in-transit budget](#eth-in-transit-budget).

**Data model.** Rebalancing works **per CMv2 node operator id**. Phase 3 uses the definitions of [Target stake in CMv2](./lip-38.md#target-stake-in-cmv2) from LIP-38: `operatorWeight`, `externalStake`, `totalExternalStake` and `currentStake` are used as defined there, and the following definitions replace or extend the rest **in Phase 3 only**:

- **`moduleTotalWeight`** — the sum of `operatorWeight` over operators participating in the calculation, **excluding** operators inside the grace period (see the grace period below).
- **`moduleStake`** — the sum of `currentStake` over participating operators, **excluding** operators inside the grace period.
- **`moduleInTransit`** — the part of the protocol's ETH in transit that is expected to be deposited into CMv2 (see [ETH-in-transit budget](#eth-in-transit-budget)). Used **only in Phase 3**, and computed once at its start.
- **`targetStake`** = `(moduleStake + moduleInTransit) × operatorWeight / moduleTotalWeight`.
- **Zero-weight operators.** An operator with zero `operatorWeight`, for example one outside any `OperatorGroup`, has a `targetStake` of `0`, so Phase 3 gradually withdraws all its CMv2 stake. This is intended. While such an operator has stake, the operator-level trigger holds, so other over-target operators are also reduced to their targets.
- **Exit source.** External stake counts toward `currentStake`, but rebalancing exits only the operator's **CMv2** validators. If an operator's excess over `targetStake` is larger than its CMv2 stake, rebalancing can exit at most its CMv2 stake, and the rest of the excess stays.
- **Request types.** All CMv2 validators use `0x02` credentials; rebalancing prefers PWRs but **issues an FWR** for an operator that has no PWR-eligible validator (see [PWR vs. FWR selection](./lip-38.md#shared-iterator-mechanics)).

Phase 1 is unchanged: its criterion 4 keeps the LIP-38 definitions, which count all operators of the module, including those inside the grace period. The `ACTIVE_REBALANCING_*` keys do not affect how withdrawals for the withdrawal queue are ordered.

| `OracleDaemonConfig` key                 | Type          | Meaning                                                                                                                                                   |
|------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ACTIVE_REBALANCING_ENABLED`             | bool          | Global on/off for Phase 3.                                                                                                                                |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | Max stake that may exit for rebalancing in one WO report.                                                                                                 |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | Operator-level trigger: `currentStake` over `targetStake` as a share of `targetStake`.                                                                    |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | Module-level trigger: the sum of over-target stake across all operators as a share of total module stake.                                                 |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | Epochs since the operator's first validator `activation_epoch` before it counts toward `moduleStake`/`moduleTotalWeight` and participates in rebalancing. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | Max ETH in transit across the protocol up to which Phase 3 may add withdrawals (see [ETH-in-transit budget](#eth-in-transit-budget)).                     |

All six keys are editable by the CM Committee ([CMC](./lip-33.md#cmc)) directly through a dedicated contract, the `ActiveRebalancingConfigManager` (see [Active rebalancing config manager](#active-rebalancing-config-manager)).

**Trigger.** Phase 3 requires `ACTIVE_REBALANCING_ENABLED` to be set and a positive [ETH-in-transit budget](#eth-in-transit-budget), and runs when **one or more** of the following conditions holds:

1. **Operator-level** — at least one operator's `currentStake` exceeds `targetStake × (1 + ACTIVE_REBALANCING_OPERATOR_EXCESS_BP / 10,000)`;
2. **Module-level** — the sum of stake above target stake across all operators within the module exceeds a defined percentage of the total module stake.
   `Σ max(0, currentStake − targetStake) > moduleStake × ACTIVE_REBALANCING_MODULE_EXCESS_BP / 10,000`
   (summed over operators outside the grace period).

While neither condition holds, Phase 3 stays dormant, so small temporary differences do not create exit churn.

**Stopping condition.** The trigger conditions are evaluated once, at the start of Phase 3. If either holds, the iterator fixes `targetStake` of every participating operator at that moment and adds rebalancing requests until one of the following happens:

1. the next step's weight exceeds the remaining `rebalancingBudget` (see [ETH-in-transit budget](#eth-in-transit-budget)), in which case that step is not added, or the shared per-report exit limit or the cap of 200 records is reached;
2. every operator that was above its fixed `targetStake` at the start of Phase 3 has an excess over it below one `EXIT_ITERATION_CHUNK`, accounting for withdrawals already allocated in the current report;
3. none of the operators still at least one `EXIT_ITERATION_CHUNK` above their fixed `targetStake` has a validator that can be selected, for example because the rest of their excess is external stake. While other operators can still be reduced, such an operator is skipped.

An operator gets more rebalancing requests only while it is at least one `EXIT_ITERATION_CHUNK` above its fixed `targetStake`. The targets are fixed so they do not drop as the report's own withdrawals reduce `moduleStake`; between reports, `moduleInTransit` does the same job. Rebalancing runs down to the target, not just below the trigger thresholds, so small later deviations do not trigger it again in every report.

A **new-operator grace period** applies: an operator is **excluded from the rebalancing calculation entirely** before its first validator activation and while fewer than `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` epochs have elapsed since that activation — its balance does not count toward `moduleStake`, its weight does not count toward `moduleTotalWeight`, and it is neither ranked nor targeted by rebalancing exits.

**Activation epoch.** Every Oracle MUST derive the grace period from the same source, or reports diverge and no quorum forms. It is taken from the CL state at the report's `refSlot`:

```python
def in_grace_period(operator_keys, state, ref_epoch):
    activation_epochs = [
        v.activation_epoch
        for v in state.validators
        if v.pubkey in operator_keys and v.activation_epoch <= ref_epoch
    ]
    if not activation_epochs:
        return True
    first_activation_epoch = min(activation_epochs)
    return ref_epoch - first_activation_epoch < ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS
```

**Bounds.** The total rebalancing stake added to the report is capped at `rebalancingBudget`, at most `ACTIVE_REBALANCING_RATE_LIMIT` (see [ETH-in-transit budget](#eth-in-transit-budget)). It weighs a PWR at its `amount` and an FWR at the stake it removes: the validator's balance plus its pending top-ups and incoming consolidations, capped at its maximum effective balance, minus the PWRs this report already has for that validator. Rebalancing requests also count toward the remaining shared [per-report exit limit](./lip-38.md#shared-iterator-mechanics). Rebalancing reduces excess stake; it does not guarantee that the withdrawn ETH is redeposited or that it reaches a specific under-target operator. That depends on future withdrawal demand, available buffer ETH, and the normal deposit-allocation rules.

**Weight changes.** CMv2 operator weights can change at any time, for example, due to ValMart weight boosts or strikes ([LIP-42](./lip-42.md)). Phase 3 uses the current weights, so a weight change can trigger rebalancing withdrawals from operators that became over-target. This is intended and bounded by the [ETH-in-transit budget](#eth-in-transit-budget).

**Ordering.** When it runs, the iterator ranks over-target CMv2 operators by, in order:

1. **Target-stake deviation** — node operators rank by the deviation `currentStake − targetStake`; the operator furthest **above** target ranks first.
2. **Already-requested validators** — validators with PWR demand already allocated **within this report** rank first, but only while their remaining balance stays PWR-eligible (at least 33 ETH). This concentrates exited balance into as few validators as possible.
3. **Smallest PWR-eligible validator** — prefer the validator with the smallest balance that is greater than or equal to 33 ETH and take a PWR from it, so the validator stays active. Ties are broken by the lowest validator index.
4. **Oldest validator (FWR)** — only if the operator has no PWR-eligible validator: the validator with the lowest validator index among those with no in-flight PWR, exited with an FWR.

#### ETH-in-transit budget

When rebalancing requests a withdrawal, that ETH leaves `moduleStake` at once, but it reaches an under-target operator only after it is deposited again — after the CL exit churn and withdrawal delay, the `WithdrawalVault`, an AccountingOracle report and the Lido buffer. This takes one to several days, i.e. many WO reports. If the targets were computed from `moduleStake` alone, each of those reports would see a smaller module and smaller targets, and rebalancing would keep withdrawing from operators it has already reduced.

Phase 3 therefore keeps the ETH in transit in the targets, and also caps it with a CMC-set limit:

```
ethInTransit = depositableEther                      // Lido.getDepositableEther(): deposits reserve + unreserved buffer
             + max(0, inFlightAll                    // all balance requested for withdrawal and not yet withdrawn
                    + withdrawalVaultBalance
                    + elRewardsVaultBalance
                    − (unfinalizedStETH − withdrawalsReserve))  // WQ demand the buffer does not cover yet

(_, allocatedNew, _)   = StakingRouter.getDepositAllocations(ethInTransit, false)  // initial 32 ETH deposits to new keys
(_, allocatedTopUp, _) = StakingRouter.getDepositAllocations(ethInTransit, true)   // top-ups
moduleInTransit = max(allocatedNew[CMv2 module index], allocatedTopUp[CMv2 module index])

rebalancingBudget = min(ACTIVE_REBALANCING_RATE_LIMIT,
                        max(0, ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT − ethInTransit))
```

- **`inFlightAll`** counts every withdrawal requested earlier and not yet withdrawn, from all four sources and by the per-validator rules of [In-flight withdrawals](./lip-38.md#in-flight-withdrawals), but **without the horizon `T`**: a request counts however late it is expected to arrive. It also includes the requests added by Phases 1 and 2 of this report.
- **When computed.** `ethInTransit`, `moduleInTransit` and `rebalancingBudget` are computed once, at the start of Phase 3, after Phases 1 and 2 have added their requests, at the same moment the targets are fixed (see the stopping condition above). Phases 1 and 2 do not use them.
- **Module split.** The Oracle splits `ethInTransit` across modules with the `StakingRouter` view `getDepositAllocations`, called at the reference block, once with `false` and once with `true`, and takes the larger CMv2 entry as `moduleInTransit`.
- **Deposits reserve first.** Lido fills the [deposits reserve](./lip-35.md#deposit-reserve) before it covers the WQ, so the depositable buffer always goes to the modules. Of the ETH still to arrive, only the part above the WQ demand the buffer does not cover yet returns to the modules; ETH that finalizes the WQ does not. The Oracle does not model the reserve being refilled on later AccountingOracle reports, so `moduleInTransit` can be lower than what CMv2 actually receives. Since `ethInTransit` is at least the depositable buffer, `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT` must be set above the deposits reserve target. Otherwise, a full reserve alone blocks Phase 3 until deposits spend enough of it.
- **Stuck buffer.** `ethInTransit` also counts new stake waiting in the buffer. If the buffer cannot be deposited, for example because the modules have no free keys, the budget shrinks and Phase 3 can stop. This is intended: more withdrawals would only add to the stuck buffer.
- **Pending deposits** are already counted in `currentStake`, so each withdrawn ETH is counted exactly once on its way back: in `moduleInTransit` until it is deposited, then in `currentStake`.
- **Grace period.** `moduleInTransit` is counted in full, even though part of it may be deposited to operators inside the grace period. This can only raise the targets of participating operators, so it never adds withdrawals.

Phase 3 runs only if `rebalancingBudget` is positive. A step whose weight (see [Bounds](#phase-3--active-rebalancing)) exceeds the remaining `rebalancingBudget` is not added, and Phase 3 stops. Phase 3 therefore adds at most `rebalancingBudget`, and rebalancing never pushes ETH in transit above `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`. `moduleInTransit` prevents repeated withdrawals while the ETH is deposited as predicted.

### OracleDaemonConfig

This LIP **adds the following keys** to the contract: CMv2's six Phase 3 active-rebalancing keys (see [Phase 3 — Active rebalancing](#phase-3--active-rebalancing) for their meaning):

| Key                                      | Type          | Default | Meaning                                                                                                                                                   |
|------------------------------------------|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ACTIVE_REBALANCING_ENABLED`             | bool          | —       | Global on/off for Phase 3.                                                                                                                                |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | —       | Max stake that may exit for rebalancing in one WO report.                                                                                                 |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | —       | Operator-level trigger: `currentStake` over `targetStake` as a share of `targetStake`.                                                                    |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | —       | Module-level trigger: the sum of over-target stake across all operators as a share of total module stake.                                                 |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | —       | Epochs since the operator's first validator `activation_epoch` before it counts toward `moduleStake`/`moduleTotalWeight` and participates in rebalancing. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | —       | Max ETH in transit across the protocol up to which Phase 3 may add withdrawals.                                                                           |

### Active rebalancing config manager

A new contract, `ActiveRebalancingConfigManager`, is **added** that lets the CM Committee ([CMC](./lip-33.md#cmc)) update the six `ACTIVE_REBALANCING_*` keys on `OracleDaemonConfig` (see [`OracleDaemonConfig`](#oracledaemonconfig)) directly. Updates take effect immediately: there is no motion or objection period, so the CMC can react at any time, e.g. switch Phase 3 off during an incident.

- **Caller** — only the CMC multisig can call the setters, as the only holder of `ACTIVE_REBALANCING_MANAGER_ROLE`. The role admin is the Aragon Agent.
- **Allowed keys** — the manager has one setter for each of the six `ACTIVE_REBALANCING_*` keys and MUST NOT be able to update any other key. `OracleDaemonConfig` gates all keys behind a single `CONFIG_MANAGER_ROLE`, so this is the only thing that stops the CMC from changing other Oracle parameters.
- **Role** — the manager is granted `CONFIG_MANAGER_ROLE` on `OracleDaemonConfig`. The CMC multisig itself MUST NOT hold the role.
- **Initial values** — the keys are set by the DAO vote that enacts this LIP. The manager only updates existing keys.
- **Value validation** — the manager MUST validate every value set by the CMC against the rules below and revert otherwise. The `MIN_VALUE` and `MAX_VALUE` bounds for each numeric key will be agreed upon before deployment and published.
- **Immutable bounds** — the `MIN_VALUE` and `MAX_VALUE` of every numeric key are immutable and set only at deployment. To change them, a new manager is deployed, and a DAO vote moves `CONFIG_MANAGER_ROLE` to it. To replace the CMC multisig, a DAO vote moves `ACTIVE_REBALANCING_MANAGER_ROLE`.

| Key                                      | Type          | Allowed values                    | Notes                                                                                                    |
|------------------------------------------|---------------|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| `ACTIVE_REBALANCING_ENABLED`             | bool          | `true` / `false`                  | No bound; the CMC can switch Phase 3 on and off.                                                         |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Upper bound caps how much stake rebalancing can exit per report.                                         |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound keeps small deviations from triggering rebalancing.                                          |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound keeps small deviations from triggering rebalancing.                                          |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound protects newly onboarded operators; upper bound limits how long an operator can stay exempt. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Upper bound limits how far rebalancing can push the ETH in transit.                                      |

**Choosing the bounds.** Two bounds can block Phase 3 if they are set too low. The `MIN_VALUE` of `ACTIVE_REBALANCING_RATE_LIMIT` MUST be above one `EXIT_ITERATION_CHUNK`; otherwise, the CMC could set a limit that a single step does not fit. The `MAX_VALUE` of `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT` MUST be well above the deposits reserve target, so that the CMC can still raise the limit if the target grows. A later change of `EXIT_ITERATION_CHUNK` or the deposits reserve target has to take these bounds into account.

Values are stored as the shortest big-endian bytes, at least one byte long: `false` and `0` are `0x00`, `256` is `0x0100`. The DAO vote that sets the initial values uses the same encoding.

```solidity
interface IActiveRebalancingConfigManager {
    function setEnabled(bool enabled) external;
    function setRateLimit(uint256 rateLimit) external;              // ETH
    function setOperatorExcessBP(uint256 excessBP) external;
    function setModuleExcessBP(uint256 excessBP) external;
    function setGracePeriodEpochs(uint256 epochs) external;
    function setMaxEthInTransit(uint256 maxEthInTransit) external;  // ETH
}
```

### Upgrade

The Oracle release with Phase 3 and the `ActiveRebalancingConfigManager` contract are deployed before the vote. The DAO vote that enacts this LIP then:

1. sets the six `ACTIVE_REBALANCING_*` keys on `OracleDaemonConfig`, with `ACTIVE_REBALANCING_ENABLED` set to `false`;
2. grants `CONFIG_MANAGER_ROLE` to the `ActiveRebalancingConfigManager`, and `ACTIVE_REBALANCING_MANAGER_ROLE` on it to the CMC multisig;
3. increments the WO consensus version via `setConsensusVersion`, so that all Oracles start using the new logic from the same report.

The keys MUST be set in the same vote as the new consensus version or earlier: `OracleDaemonConfig` reverts when a missing key is read, and the Oracle could not build a report. The CMC switches Phase 3 on later, after the CMv1 to CMv2 migration ends (see [Security Considerations](#security-considerations)).

## Security Considerations

Phase 3 requests are regular WO withdrawal request intents, so the [Security Considerations](./lip-38.md#security-considerations) of LIP-38 apply to them. The considerations below are specific to active rebalancing.

- **Migration safety.** The explicit `ACTIVE_REBALANCING_ENABLED` switch ensures active rebalancing cannot interfere with migration sequencing.
- **Active rebalancing: known limitations.** The Oracle models only how the ETH in transit is split across modules, not which CMv2 operators receive it, and it assumes the `StakingRouter` allocation does not change before the ETH is deposited. The following effects are accepted, bounded by the [ETH-in-transit budget](#eth-in-transit-budget), and mitigated manually by the CMC through the rebalancing parameters:
  - **Allocation drift.** If the WQ, the module shares or the module limits change before the ETH is deposited, less of it reaches CMv2 than `moduleInTransit` predicted. Once that ETH leaves transit, the targets drop and rebalancing can withdraw again from operators it has already reduced.
  - **Tracked balance lag.** The `StakingRouter` measures CMv2 by the balances tracked in the module, which decrease only once a withdrawal is proven ([LIP-42](./lip-42.md#new-balance-tracking-mechanism-for-cmv2)). Until then, the withdrawn stake counts both there and in `ethInTransit`, so `moduleInTransit` can be lower than what CMv2 later receives. The targets are then too low, and rebalancing can withdraw more than needed.
  - **Stake leaving CMv2.** The `StakingRouter` deposits into the least-filled modules first, up to their share limits, so ETH withdrawn from CMv2 can go to other modules. `moduleInTransit` predicts this, so the targets drop with the module, and Phase 3 keeps reducing over-target operators until the module shrinks to the level of its under-filled operators.
  - **Recipient capacity.** The Oracle does not check that the under-target operators can take more stake (free keys, top-up headroom, the top-up allocation flag of [LIP-33](./lip-33.md#top-up-allocation-switch), a target limit). A Node Operator can reduce its capacity at any time. Stake withdrawn for an operator without capacity is deposited back to other operators, often the ones it was taken from, and the cycle repeats once per round trip of the ETH while the deviation persists.
  - **Migration consolidations.** Consolidations from CMv1 to CMv2 place stake on the operator chosen for the migration, not by weight, and move the external stake of a group onto one sub-operator. Phase 3 SHOULD stay disabled until the migration ends.
- **Weight and stake manipulation.** A Node Operator can change the inputs of Phase 3 on its own: raise its weight right before a WO `refSlot` and lower it afterwards (fee discount and bonding ratio changes apply to the weight immediately; see [LIP-42](./lip-42.md#stake-allocation-weight-manipulation-via-cancelled-requests)), lock LDO to boost the weight of its whole `OperatorGroup`, or change its group's external stake by exiting CMv1 validators. Each change can make other operators over-target and cost them stake and rewards during the exit and deposit queues. The extra requests also cost EIP-7002 fees, paid by the caller of `processWithdrawalIntents`, normally the [Triggerable Withdrawals Bus Bot](./lip-38.md#triggerable-withdrawals-bus-bot). Operators whose weight does not yet reflect slashing or strikes are a similar case. The [ETH-in-transit budget](#eth-in-transit-budget) limits both how much each report withdraws and how much can be in transit before earlier withdrawals are redeposited, so repeated changes cannot add withdrawals faster than the ETH returns. The CMC can stop new rebalancing requests at any moment through the [Active rebalancing config manager](#active-rebalancing-config-manager): switch `ACTIVE_REBALANCING_ENABLED` off, lower `ACTIVE_REBALANCING_RATE_LIMIT` or `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`, or raise the thresholds. This stops a malicious manipulation as soon as it is detected. Rebalancing intents already queued in the `TriggerableWithdrawalsBus` still execute, unless the DAO clears the whole queue (see [Clearing the queue](./lip-38.md#clearing-the-queue)). The operator is then addressed through the usual CMC and DAO procedures, such as the [General Delayed Penalty](./lip-33.md#general-penalty-with-confirmation).
- **Withdrawing a Node Operator's stake via strikes.** The CMC can cause a Node Operator's existing stake to be withdrawn by issuing an excessive number of strikes, since strikes lower the stake allocation weight and with it the `targetStake` (see [LIP-42](./lip-42.md#blocking-deposits-to-a-node-operator-via-strikes)). The CMC also controls the rebalancing parameters, so it can speed this up within the bounds of the [Active rebalancing config manager](#active-rebalancing-config-manager). This risk is accepted. The CMC is expected to issue strikes and change the parameters only within its mandate.
- **Grace period.** Excluding new operators from the rebalancing calculation entirely (no contribution to `moduleStake`/`moduleTotalWeight`, not ranked, not targeted) prevents them from inducing immediate rebalancing pressure right after onboarding. Residual risk: a drained operator can be re-onboarded under a fresh Node Operator id and re-receive stake through normal deposit allocation while immune to rebalancing for the grace window. This requires CMC to add the new Node Operator to an `OperatorGroup` via Easy Track (see [LIP-33](./lip-33.md#operator-addition-to-operatorgroup)) and is further bounded by the [ETH-in-transit budget](#eth-in-transit-budget): at most `ACTIVE_REBALANCING_RATE_LIMIT` per report and at most `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT` in transit.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
