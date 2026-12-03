---
lip: 45
title: Core and Oracle Hardening
status: WIP
author: Raman Siamionau (@F4ever)
discussions-to: <create a thread on https://research.lido.fi/ and drop the link here>
created: 2026-11-26
---

# LIP-45. Core and Oracle Hardening

## Simple Summary

This proposal fixes several known issues in the Lido core contracts and the off-chain oracle. None of them lets anyone take funds. Four of them let a third party delay the daily oracle report or deposits, and one of them leaves a small amount of ETH locked in the withdrawal queue for good.

The proposal makes five changes:

1. **Withdrawal Queue.** Finalization batches follow report periods, and the queue locks exactly the ETH that the finalized requests can claim, up to 2 wei of rounding per request. The proposal also fixes three smaller bugs: a resumed `calculateFinalizationBatches` call with a spent budget reverts with `InvalidState`, a front-run `permit` makes a withdrawal request revert, and `findCheckpointHints` reverts after one request that it cannot find.
2. **Keys read on-chain by the oracle.** The oracle reads the used validator keys from the staking module contracts at the reference block instead of from Keys API. The keys and the node operators then come from the same block, and the oracle no longer depends on Keys API.
3. **Deposit pause replay.** After the DAO unpauses deposits, anyone can submit the guardian's earlier pause signature again and pause deposits for up to the validity period of the signature. An unpause now revokes all earlier pause signatures.
4. **Activation limit in the sanity checker.** Deposits to withdrawable validators are credited without the activation churn, so an honest report can exceed the activation limit of `OracleReportSanityChecker`, and an operator can cause this on purpose. The activation limit is removed.
5. **Neutral reference name.** The reference of an oracle report may stop being a slot if Ethereum changes its slot duration. `refSlot` in the sanity checker and the second-opinion oracle is renamed to `frameRef` in advance, so that these non-upgradable contracts stay correct if that happens.

## Abstract

We propose to:

- upgrade `WithdrawalQueueERC721` to a new implementation in which `calculateFinalizationBatches` builds one batch per report period and charges the budget with the exact `prefinalize` price;
- switch every module of `lido-oracle` from Keys API to on-chain reads of the used keys at the reference block;
- make `DepositSecurityModule.unpauseDeposits` revoke the pause intents for earlier blocks. The fix is part of the new `DepositSecurityModule` that [LIP-44](./lip-44.md) deploys;
- remove the activation limit `appearedEthAmountPerDayLimit` from `OracleReportSanityChecker`. The change is part of the replacement checker that [LIP-39](./lip-39.md) deploys;
- rename `refSlot` to `frameRef` in `OracleReportSanityChecker` and `SecondOpinionOracle`, which [LIP-39](./lip-39.md) deploys.

The proposal requires [LIP-39](./lip-39.md) and [LIP-44](./lip-44.md).

## Motivation

### Withdrawal Queue

`calculateFinalizationBatches` is the view that the oracle uses to choose which requests to finalize within the ETH budget of the report. `prefinalize` then computes how much ETH the report locks for these batches, and claims pay each request at its own share rate. The three computations do not agree:

- **Mixed batches lock ETH that no one can claim** ([core#2039](https://github.com/lidofinance/core/issues/2039)). The view extends a batch if a request is on the same side of `_maxShareRate` as the previous one, or if both were placed in the same report period. Shares of a request are rounded down, so at a share rate of about 1.27 a 100 wei request has its own share rate about 0.7% above the protocol rate. After a share rate decrease, such a request sits "above the line" with the discounted requests of the previous period and "in the same period" with the nominal requests of its own period. The view joins all of them into one batch. `prefinalize` prices the batch as a whole and locks the nominal amount, while claims pay the discounted requests their discounted amount. The difference stays in `lockedEtherAmount`, and no request and no role can withdraw it. All stETH holders pay the loss.
- **The lock can exceed the budget** ([core#2040](https://github.com/lidofinance/core/issues/2040)). The view debits each request at its own price, while `prefinalize` prices each batch at its aggregate share rate and rounds once. The batch price can be higher than the sum the view debited: by rounding (up to `n - 1` wei for a batch of `n` requests), by dust requests, and by the mixed batches above. If the buffer has no ETH above the budget, `finalize` fails and `submitReportData` reverts.
- **`InvalidState` on a spent budget** ([core#850](https://github.com/lidofinance/core/issues/850)). A resumed call with `remainingEthBudget == 0` reverts with `InvalidState` instead of returning the state unchanged.
- **A front-run `permit` makes the request revert** ([core#803](https://github.com/lidofinance/core/issues/803)). `requestWithdrawalsWithPermit` and `requestWithdrawalsWstETHWithPermit` call `permit` unconditionally. Anyone can copy the signature from the mempool and submit it first. The nonce is then used, `permit` reverts, and the request reverts with it, even though the allowance is already in place.
- **`findCheckpointHints` reverts after a `NOT_FOUND` hint** ([core#1632](https://github.com/lidofinance/core/issues/1632)). The loop sets the start of the next search to the found hint. When the hint is `NOT_FOUND` (`0`), the next search starts at `0` and reverts with `InvalidRequestIdRange`, so one unfinalized request breaks the whole call.

### Keys from Keys API

The oracle gets the used keys of all staking modules from Keys API and accepts any snapshot at or after the reference block. It reads the node operators from the contracts at the reference block. The two sources can disagree.

An attacker pre-deposits 1 ETH to its own key with the Lido withdrawal credentials. Right after the reference block, the attacker creates a new operator in a permissionless module with this key, and Lido deposits to it. The Keys API snapshot is newer than the reference block, so the key is used and the validator counts towards `clValidatorsBalanceGwei`. The operator does not exist at the reference block, so `get_lido_validators_by_node_operators` drops the validator with a warning and its balance is missing from `validatorBalancesGweiByStakingModule`. The report fails `InconsistentValidatorsBalanceByModule`, and the committee has to agree on corrected data before the deadline, or the frame is missed.

The root cause is that the oracle mixes data from two blocks. Keys API is also an off-chain service that every oracle operator has to run and keep in sync with the execution client, and its availability is one more condition for a report.

### Deposit pause replay

A guardian pauses deposits with `pauseDeposits(blockNumber, sig)`, where `sig` signs the pause message for `blockNumber`. Anyone can relay the signature, and the DSM accepts it while `block.number - blockNumber <= pauseIntentValidityPeriodBlocks`. The DSM does not record which pause intents it has already accepted, and `unpauseDeposits` only clears the flag ([core#1947](https://github.com/lidofinance/core/issues/1947)).

The pause signature becomes public when it is relayed. After the incident is resolved and the DAO unpauses deposits, anyone can submit the same signature again while it is still valid and pause deposits again. With the current validity period of 6,646 blocks (about 22 hours), a third party can keep the deposits paused for most of a day after each unpause, unless the DAO first shortens the validity period.

### Activations without churn

`OracleReportSanityChecker` limits how much ETH can move from the pending balance of Lido to the balance of its validators during a report period:

```
activatedBalance = preCLPendingBalance + deposits - postCLPendingBalance

activatedBalance <= appearedEthAmountPerDayLimit * timeElapsed / 1 day
                  + MAX_VALIDATOR_EFFECTIVE_BALANCE
```

The pending balance is the sum of Lido deposits that wait in the pending deposit queue of the consensus layer. The limit assumes that every deposit goes through the activation churn of 256 ETH per epoch, that is 57,600 ETH per day. With the burst margin of 2,048 ETH, a one-day frame allows 59,648 ETH.

This assumption does not hold. `process_pending_deposits` (Electra) handles a deposit by the state of its validator:

| Validator | Deposit |
|---|---|
| Not exiting | Credited and charged to the churn. Processing stops when the churn of the epoch is used up |
| Exiting, not withdrawable yet | Postponed to the end of the queue |
| Withdrawable | Credited at once, not charged to the churn |

Deposits to withdrawable validators are limited only by `MAX_PENDING_DEPOSITS_PER_EPOCH` (16 deposits per epoch), not by amount. The pending balance of Lido can then decrease by more than the churn allows, and an honest report exceeds the limit.

The attack:

1. The depositor bot ([LIP-44](./lip-44.md)) tops up the validators of an operator of a permissionless module as usual, and the top-ups enter the queue.
2. While the top-ups are pending, the operator exits these validators.
3. The consensus layer postpones the top-ups until the validators are withdrawable and then credits them without the churn.

A one-day report fails with `IncorrectTotalActivatedBalance` once the ETH activated through the churn and without it exceeds 59,648 ETH. Top-ups alone can do this. If Lido deposits use the whole churn of the day (57,600 ETH), more than 2,048 ETH of top-ups to withdrawable validators is enough.

### Reference name

Oracle frames are measured in slots and epochs today. Ethereum may change the slot time: [EIP-7782](https://eips.ethereum.org/EIPS/eip-7782) proposes 6-second slots, and [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) makes the slot time configurable at runtime. Either change would make frames shorter, so the oracle frames may have to move to wall-clock time. The reference of an oracle report would then be a timestamp instead of a slot.

`OracleReportSanityChecker` and `SecondOpinionOracle` from [LIP-39](./lip-39.md) use the reference only as a lookup key. They work the same with a slot or a timestamp, but they call it `refSlot`. Misleading name would stay in the ABI, events and errors until the contracts are replaced. This proposal renames it in advance.

## Specification

### Withdrawal Queue

We propose a new implementation of `WithdrawalQueueERC721` with the changes below. The external interface does not change.

#### Batches follow report periods

A batch of `calculateFinalizationBatches` consists of exactly the requests placed during one report period, that is, requests with the same `reportTimestamp`. The share rate changes only inside the report transaction, so all requests of one period are placed at the same protocol share rate. The shares of a request are rounded down, so its stETH exceeds the value of its shares at the protocol rate by less than the value of one share, and its own share rate can be slightly above the protocol rate. A period batch is therefore priced on one side of `_maxShareRate`, and only single requests within this rounding of `_maxShareRate` can be on the other side. Claims pay them less by at most this rounding (see [Known Issues](#known-issues)). A period is never split across batches, so the rounding protection of [core#442](https://github.com/lidofinance/core/issues/442) is kept.

A new batch starts on every change of `reportTimestamp`. The loop stops when `batchesLength` reaches `MAX_BATCHES_LENGTH` (36) and a new batch is needed.

#### Exact pricing

A new internal helper prices the range `(_preStartRequest, _endRequest]` as one batch:

```solidity
/// @dev calculate the ether to lock and the shares to burn on finalization of the range of
///  `(_preStartRequest, _endRequest]` as a single batch with the given `_maxShareRate`
function _calcBatchToFinalize(
    WithdrawalRequest memory _preStartRequest,
    WithdrawalRequest memory _endRequest,
    uint256 _maxShareRate
) internal pure returns (uint256 eth, uint256 shares);
```

`eth` is the stETH of the range if its aggregate share rate is at or below `_maxShareRate`, and `shares * _maxShareRate / 1e27` otherwise. The helper compares `stETH * 1e27` with `shares * _maxShareRate` exactly, without a rounded share rate, so `eth = min(stETH, shares * _maxShareRate / 1e27)`. `calculateFinalizationBatches`, `prefinalize` and `_calculateClaimableEther` all use this helper.

`calculateFinalizationBatches` charges each request with the growth of its batch price: `_calcBatchToFinalize(batchPreStart, request) - batchEth`, where `batchEth` is the price of the batch before the request. The batch price never decreases when the batch is extended: both terms of the `min` are cumulative sums that never decrease, and `_maxShareRate` is the same for the whole call. With a rounded share rate in the comparison this would not hold: a request could move the batch from the nominal to the discounted side and lower its price. On a resumed call the view recomputes the price of the last batch from the state. As a result:

```
prefinalize(batches).ethToLock == initial budget - remainingEthBudget
```

to the wei, so a set of batches that the view returns always fits the budget.

#### `prefinalize` enforces report periods

`prefinalize` reverts with `BatchSpansReportPeriods()` if the first and the last request of a batch have different `reportTimestamp`. Request timestamps never decrease, so the whole batch is then in one period. The check costs one storage read per batch. A report can then lock only what its requests can claim, whatever batches the oracle submits.

#### `InvalidState`

`calculateFinalizationBatches` reverts with `InvalidState` only if `_state.finished` is true. A call with a zero budget returns the state with `finished = true` if the next request does not fit.

#### `permit` front-run

`requestWithdrawalsWithPermit` and `requestWithdrawalsWstETHWithPermit` call `permit` through a helper. If `permit` reverts, the helper accepts the call when both of the following are true:

- `block.timestamp <= _permit.deadline`;
- the allowance of the caller to the queue is at least `_permit.value`.

Otherwise it bubbles up the original revert reason. The deadline still limits the time when the transaction can be executed.

#### `findCheckpointHints`

`findCheckpointHints` moves the start of the next search to the found hint only if the hint is not `NOT_FOUND`. The hints of sorted request IDs are non-decreasing, so the result does not change for the other requests.

#### Oracle

The oracle keeps using `calculateFinalizationBatches` as today and needs no change.

### Keys read on-chain

Every module of `lido-oracle` (accounting, ejector and the performance oracles of the staking modules) reads the used validator keys from the staking module contracts at the reference block. A key is used if its index is below the number of deposited keys of its node operator. Modules never decrease this number and never change the keys below it. Node operators, keys and the rest of the contract state of a report then come from the same block.

**One key set per report.** The oracle reads the keys once, at the reference block, and uses them also for reads at older blocks (the safe border search, past frames of the performance oracles). Used keys are never removed, so the set covers every earlier block, and Keys API also returned the latest keys there.

The oracle no longer uses Keys API and has no fallback to it. The change requires a consensus version bump, see [Upgradability](#upgradability).

**Unknown node operators.** The oracle fails instead of logging a warning when a used key belongs to a node operator that does not exist at the reference block. With keys read at the reference block this cannot happen, so the failure marks inconsistent data and stops the oracle from building a report that the contract rejects.

**Duplicate keys.** If the same public key is used twice, in one module or in two, the oracle stops and builds no report. The oracle cannot tell which operator owns the validator. Used keys never change, so the oracle stays stopped until a release that resolves the duplicate, see [Known Issues](#known-issues). This is the same as with Keys API today.

**Pre-deposited keys.** A third party can deposit to a vetted key before Lido does, so the key can be on the consensus layer before it is used at the reference block. Such a validator is not a Lido validator in this report and is counted neither in the total nor in any module. It becomes a Lido validator in the first report whose reference block includes the Lido deposit.

### DepositSecurityModule

#### Pause intents revoked by an unpause

The DSM stores the block of the last unpause:

```solidity
error PauseIntentBeforeUnpause();

/// @return The block number of the last `unpauseDeposits` call, or zero before the first one.
function getLastUnpauseBlock() external view returns (uint256);
```

- `unpauseDeposits` stores `block.number` as the last unpause block.
- `pauseDeposits(blockNumber, sig)` reverts with `PauseIntentBeforeUnpause()` if `blockNumber` is below the last unpause block. The check comes after the `PauseIntentExpired()` check and applies to a signed intent and to a direct call by a guardian alike.

A pause intent for the block of the unpause or later is accepted. The guardians sign new intents for the current block, so a pause after an unpause works as before. The signed message format, the guardian set and the validity period do not change.

#### Deployment

The fix is part of the new `DepositSecurityModule` that [LIP-44](./lip-44.md) deploys, and this LIP does not deploy a DSM of its own. The last unpause block is `0` after the deployment, so the DSM accepts the same pause intents as before until the first unpause.

### OracleReportSanityChecker

#### Activation limit removed

`_checkCLPendingBalanceAndCalculateMaxPossibleActivatedBalance` no longer compares `activatedBalance` with a limit. It still:

- reverts with `IncorrectTotalPendingBalance` if `postCLPendingBalance > preCLPendingBalance + deposits + externalPendingBalanceCapEth`;
- computes `activatedBalance = max(preCLPendingBalance + deposits - postCLPendingBalance, 0)`;
- returns `maxPossibleActivatedBalance = activatedBalance + ordinaryCLRewardsAllowance` for the per-module invariant of [LIP-39](./lip-39.md) (`IncorrectTotalModuleValidatorsBalanceIncrease`). This is its only use: the aggregate CL growth is checked by the rebase limits of LIP-39, which do not use `activatedBalance`.

Removed:

- the `IncorrectTotalActivatedBalance` error;
- the `appearedEthAmountPerDayLimit` field of the packed limits;
- `setAppearedEthAmountPerDayLimit` and `APPEARED_ETH_AMOUNT_PER_DAY_LIMIT_MANAGER_ROLE`.

`LimitsList` keeps `appearedEthAmountPerDayLimit` as a deprecated field, so the other fields keep their positions, as LIP-39 requires. The checker ignores it, `getOracleReportLimits()` returns `0` for it, and `setOracleReportLimits(...)` reverts with `IncorrectLimitValue` if it is not `0`.

#### `refSlot` renamed to `frameRef`

`refSlot` is renamed to `frameRef`, the reference of the Accounting Oracle consensus report:

| Contract | Renamed |
|---|---|
| `ISecondOpinionOracle`, `SecondOpinionOracle` | `getReportHash(frameRef)`, `setReportHash(frameRef, reportHash)`, `ReportHashSet(frameRef, reportHash)` |
| `OracleReportSanityChecker` | `SecondOpinionReportConfirmed(frameRef, reportHash)`, `ConsensusReportNotProcessing(frameRef)`, `SecondOpinionReportNotReady(frameRef)`, `SecondOpinionReportHashMismatch(frameRef, consensusHash, attestedHash)` |

Only names change. Selectors, event topics and the ABI types stay the same.

#### Deployment

The changes are part of the replacement checker and the `SecondOpinionOracle` that [LIP-39](./lip-39.md) deploys, and this LIP does not deploy a checker of its own.

### Upgradability

- `WithdrawalQueueERC721` is behind `OssifiableProxy`. The DAO vote upgrades its implementation.
- The on-chain key read requires a consensus version bump of every oracle that uses the keys: `AccountingOracle`, `WithdrawalsOracle` ([LIP-38](./lip-38.md), formerly `ValidatorsExitBusOracle`) and the performance oracles of the staking modules.
- `DepositSecurityModule` is not upgradable. The fix ships in the DSM that LIP-44 deploys, see [DepositSecurityModule](#depositsecuritymodule).
- `OracleReportSanityChecker` is not upgradable. The changes ship in the checker that LIP-39 deploys, see [OracleReportSanityChecker](#oraclereportsanitychecker).
- The vote does not change the storage layout of `WithdrawalQueueERC721`.

## Rationale

**Why one batch per report period.** The side of the line is a property of the report period, not of a single request: one rounded-down request can be on the other side. A batch of one period is never mixed, so `prefinalize` and claims price it the same way, up to rounding. Merging periods of the same side saves batches but needs the side of each request, which is what goes wrong. The cost is that one report can finalize at most 36 report periods. This matters only if finalization falls behind by more than 36 reports, for example after a long bunker mode. The next reports then finalize the rest at 36 periods per report.

**Why the view charges the batch price growth.** The view and `prefinalize` then use the same function on the same ranges, so they cannot disagree, including in rounding. A margin per request only hides the difference.

**Why the oracle reads keys on-chain.** Reading everything at the reference block removes the whole class of bugs in which two sources describe different blocks, not only the case that was reported. The suggested alternative, to build per-module balances from the same validator set as the total, makes the report consistent but attributes the validator to a module by an operator that does not exist at the reference block. On-chain reads also remove Keys API as a dependency and a trusted service of the oracle, and they take about 10 seconds.

**Why an unpause revokes intents by block.** Storing one block number invalidates every earlier intent at once and needs no change to the signed message or to the council daemon. The alternative, to mark each accepted signature as used, does not stop an intent that was signed but not relayed before the unpause, and it lets a guardian's other valid intents pause deposits again.

**Why remove the activation limit instead of changing it.** The contract does not see which deposits went through the churn, and deposits to withdrawable validators are limited by count, not by amount. So any limit below the funded pending balance can reject an honest report, and the funded pending balance is already the bound by construction. The limit does not protect the rebase. Only the bound on the growth of the module balances becomes wider, see [Security Considerations](#activation-limit).

## Security Considerations

### Withdrawal Queue

The new implementation changes the batching of the view and the shared pricing helper. `prefinalize` and claims produce the same results as before for batches that do not mix nominal and discounted requests. The lock cannot exceed the budget that the view charged, so a report built from the view cannot revert in `finalize` for this reason. The `permit` fallback accepts a call only with an allowance that covers the request, so it grants no new spending rights.

### Deposit pause

The fix only adds a revert to `pauseDeposits`. A guardian can always pause with an intent for the current block, so the fix does not delay an emergency pause. An intent signed before an unpause but not yet relayed is rejected after the unpause. This is the intended effect: the DAO decided to resume deposits after that block, and a guardian who still sees the problem signs a new intent.

### Activation limit

**The rebase does not depend on the removed limit.** `activatedBalance` only splits the CL balance of Lido between the pending balance and the validators. The split does not change `postCLValidatorsBalance + postCLPendingBalance`, so the rebase stays bounded by the aggregate check of [LIP-39](./lip-39.md).

**`activatedBalance` stays bounded by construction.** `postCLPendingBalance` is not negative, so `activatedBalance <= preCLPendingBalance + deposits`: the oracle cannot report as activated more ETH than Lido has funded. The cap of the pending balance (`IncorrectTotalPendingBalance`) does not change.

**The per-module bound becomes wider.** The activated part of the `grossPositiveModuleDeltas` bound of LIP-39 was at most about 59,648 ETH per day. Now it is the funded pending balance. A compromised oracle quorum can report all of it as activated and attribute it to any module. stETH holders are not affected, but the balances of the modules, and with them the reward shares of the modules, are wrong until a correct report. That report shows the hidden deposits in the pending balance again. It fails `IncorrectTotalPendingBalance` if they exceed its deposits plus `externalPendingBalanceCapEth`, so the misreport becomes visible. A smaller misreport is fixed by the correct report without an alert.

**Oracle bugs that the limit caught.** The limit also caught bugs in the pending balance computation:

- *The oracle loses pending deposits.* The CL total decreases by the lost amount, so under LIP-39 the report needs the committee or reverts. Before, the activation limit caught this only above about 59,648 ETH per day.
- *The oracle counts pending deposits as validators balance.* The CL total does not change, and no check catches it now. Before, it was caught only above the same amount. The effect is the same as the misattribution above.

**The attack no longer works.** Deposits credited without the churn are part of `activatedBalance`, so the checks that remain accept the report.

## Known Issues

- `MAX_BATCHES_LENGTH` limits a report to 36 report periods of withdrawal requests. After a bunker mode longer than 36 reports, the backlog takes more than one report to finalize.
- A duplicate used key stops every module of the oracle (accounting, ejector and performance oracles) until a code release, as it does with Keys API today, because used keys never change. Recovery needs a release with a rule for the owner of the duplicated validator.
- Claims round down, and a request whose own share rate is above `_maxShareRate` only by the rounding of its shares is paid at `_maxShareRate`. So less than one share of stETH plus 1 wei, that is up to 2 wei while the share rate is below 2, can stay in `lockedEtherAmount` per finalized request, as before the upgrade.

## Links

- [core#2039](https://github.com/lidofinance/core/issues/2039), [core#2040](https://github.com/lidofinance/core/issues/2040), [core#850](https://github.com/lidofinance/core/issues/850), [core#803](https://github.com/lidofinance/core/issues/803), [core#1632](https://github.com/lidofinance/core/issues/1632): Withdrawal Queue issues
- [core#1947](https://github.com/lidofinance/core/issues/1947): deposit pause replay after an unpause
- [LIP-44](./lip-44.md): Optimistic Top-Ups for 0x02 Validators
- [LIP-39](./lip-39.md): Lean Oracle Rebase Sanity Check, which deploys the replacement `OracleReportSanityChecker`
- [LIP-35](./lip-35.md): balance-based accounting, which introduces the pending balance and the activation limit

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- my book
   ,   ,
  /////|
 ///// |
|~~~|  |
|===|  |
|L  |  |
| I |  |
|  P| /
|===|/
'---'
-->
