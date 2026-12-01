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

The proposal makes four changes:

1. **Withdrawal Queue.** Finalization batches follow report periods, and the queue locks exactly the ETH that the finalized requests can claim, up to about 1 wei of rounding per request. The proposal also fixes three smaller bugs: a resumed `calculateFinalizationBatches` call with a spent budget reverts with `InvalidState`, a front-run `permit` makes a withdrawal request revert, and `findCheckpointHints` reverts after one request that it cannot find.
2. **Keys read on-chain by the oracle.** The oracle reads the used validator keys from the staking module contracts at the reference block instead of from Keys API. The keys and the node operators then come from the same block, and the oracle no longer depends on Keys API.
3. **Deposit pause replay.** After the DAO unpauses deposits, anyone can submit the guardian's earlier pause signature again and pause deposits for up to the validity period of the signature. An unpause now revokes all earlier pause signatures.
4. **Activation limit in the sanity checker.** Deposits to withdrawable validators are credited without the activation churn, so an honest report can exceed the activation limit of `OracleReportSanityChecker`, and an operator can cause this on purpose. The activation limit is removed.

## Abstract

We propose to:

- upgrade `WithdrawalQueueERC721` to a new implementation in which `calculateFinalizationBatches` builds one batch per report period and charges the budget with the exact `prefinalize` price;
- switch every module of `lido-oracle` from Keys API to on-chain reads of the used keys at the reference block;
- make `DepositSecurityModule.unpauseDeposits` revoke the pause intents for earlier blocks. The fix is part of the new `DepositSecurityModule` that [LIP-44](./lip-44.md) deploys;
- remove the activation limit `appearedEthAmountPerDayLimit` from `OracleReportSanityChecker`. The change is part of the replacement checker that [LIP-39](./lip-39.md) deploys;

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

1. The top-up bot tops up the validators of an operator of a permissionless module as usual, and the top-ups enter the queue.
2. The operator exits these validators.
3. When the top-ups reach the head of the queue, the validators are withdrawable, and the top-ups are credited without the churn.

A one-day report fails with `IncorrectTotalActivatedBalance` once the ETH activated through the churn and without it exceeds 59,648 ETH. Top-ups alone can do this. If the operator also stakes to Lido so that Lido deposits use the churn, 2,048 ETH of top-ups is enough. The rebase, withdrawal finalization and stVault reports wait until the limit, which grows with time, covers the amount. No funds are lost, but the attack can be repeated.

## Specification

### Withdrawal Queue

We propose a new implementation of `WithdrawalQueueERC721` with the changes below. The external interface does not change.

#### Batches follow report periods

A batch of `calculateFinalizationBatches` consists of exactly the requests placed during one report period, that is, requests with the same `reportTimestamp`. The share rate changes only inside the report transaction, so all requests of one period share the protocol share rate and are all nominal or all discounted. A period is never split across batches, so the rounding protection of [core#442](https://github.com/lidofinance/core/issues/442) is kept.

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

`eth` is the stETH of the range if its aggregate share rate is at or below `_maxShareRate`, and `shares * _maxShareRate / 1e27` otherwise. `calculateFinalizationBatches`, `prefinalize` and `_calculateClaimableEther` all use this helper.

`calculateFinalizationBatches` charges each request with the growth of its batch price: `_calcBatchToFinalize(batchPreStart, request) - batchEth`, where `batchEth` is the price of the batch before the request. The batch price never decreases when the batch is extended. On a resumed call the view recomputes the price of the last batch from the state. As a result:

```
prefinalize(batches).ethToLock == initial budget - remainingEthBudget
```

to the wei, so a set of batches that the view returns always fits the budget.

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

The oracle no longer uses Keys API and has no fallback to it.

**Unknown node operators.** The oracle fails instead of logging a warning when a used key belongs to a node operator that does not exist at the reference block. With keys read at the reference block this cannot happen, so the failure marks inconsistent data and stops the oracle from building a report that the contract rejects.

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
- returns `maxPossibleActivatedBalance = activatedBalance + APR safety cap`, which bounds the validators balance increase (`IncorrectTotalCLBalanceIncrease`) and, with the consolidation allowance, the positive module deltas (`IncorrectTotalModuleValidatorsBalanceIncrease`).

Removed:

- the `IncorrectTotalActivatedBalance` error;
- the `appearedEthAmountPerDayLimit` field of `LimitsList` and of the packed limits;
- `setAppearedEthAmountPerDayLimit` and `APPEARED_ETH_AMOUNT_PER_DAY_LIMIT_MANAGER_ROLE`.

[LIP-39](./lip-39.md) already changes `LimitsList` and the selector of `setOracleReportLimits`, so removing the field adds no new incompatibility.

#### Deployment

The change is part of the replacement checker that [LIP-39](./lip-39.md) deploys, and this LIP does not deploy a checker of its own.

### Upgradability

- `WithdrawalQueueERC721` is behind `OssifiableProxy`. The DAO vote upgrades its implementation.
- The oracle reads keys on-chain with no change to the report, so the consensus version of `AccountingOracle` does not change.
- `DepositSecurityModule` is not upgradable. The fix ships in the DSM that LIP-44 deploys, see [DepositSecurityModule](#depositsecuritymodule).
- `OracleReportSanityChecker` is not upgradable. The change ships in the checker that LIP-39 deploys, see [OracleReportSanityChecker](#oraclereportsanitychecker).
- The vote does not change the storage layout of `WithdrawalQueueERC721`.

## Rationale

**Why one batch per report period.** The side of the line is a property of the report period, not of a single request: one rounded-down request can be on the other side. A batch of one period is never mixed, so `prefinalize` and claims price it the same way, up to rounding. Merging periods of the same side saves batches but needs the side of each request, which is what goes wrong. The cost is that one report can finalize at most 36 report periods. This matters only if finalization falls behind by more than 36 reports, for example after a long bunker mode. The next reports then finalize the rest at 36 periods per report.

**Why the view charges the batch price growth.** The view and `prefinalize` then use the same function on the same ranges, so they cannot disagree, including in rounding. A margin per request only hides the difference.

**Why the oracle reads keys on-chain.** Reading everything at the reference block removes the whole class of bugs in which two sources describe different blocks, not only the case that was reported. The suggested alternative, to build per-module balances from the same validator set as the total, makes the report consistent but attributes the validator to a module by an operator that does not exist at the reference block. On-chain reads also remove Keys API as a dependency and a trusted service of the oracle, and they take about 10 seconds.

**Why an unpause revokes intents by block.** Storing one block number invalidates every earlier intent at once and needs no change to the signed message or to the council daemon. The alternative, to mark each accepted signature as used, does not stop an intent that was signed but not relayed before the unpause, and it lets a guardian's other valid intents pause deposits again.

**Why remove the activation limit instead of changing it.** The contract cannot verify the activated amount. It does not see which deposits went through the churn and which went to withdrawable validators, and deposits to withdrawable validators are limited by count, not by amount. So any limit below the whole pending balance can reject an honest report, and the whole pending balance is already the bound by construction. Removing the limit costs little security: the activated amount only splits the CL balance between the pending balance and the validators and does not change the rebase. What is lost is a tighter bound on the validators and module balance growth, see [Security Considerations](#activation-limit).

## Security Considerations

### Withdrawal Queue

The new implementation changes the batching of a view and the shared pricing helper. `prefinalize` and claims produce the same results as before for batches that do not mix nominal and discounted requests. The lock cannot exceed the budget that the view charged, so a report built from the view cannot revert in `finalize` for this reason. The `permit` fallback accepts a call only with an allowance that covers the request, so it grants no new spending rights.

### On-chain keys

The oracle trusts the execution client for the keys, as it already does for all other contract state. A key that is used at the reference block cannot change, so the set of keys is final for the report. The oracle checks the result for duplicate keys. Without a fallback, the execution client is the only source of keys: an execution client that cannot serve historical `eth_call` at the reference block stops the oracle, as it would for any other contract read. Before the release, the reads are tested on every execution client that the oracle members run, both at a recent block and at a block as old as the safe border search can read.

### Deposit pause

The fix only adds a revert to `pauseDeposits`. A guardian can always pause with an intent for the current block, so the fix does not delay an emergency pause. An intent signed before an unpause but not yet relayed is rejected after the unpause. This is the intended effect: the DAO decided to resume deposits after that block, and a guardian who still sees the problem signs a new intent.

### Activation limit

**The rebase does not depend on the removed limit.** `activatedBalance` only says how the CL balance of Lido is split between the pending balance and the validators. Moving ETH from one to the other does not change `postCLValidatorsBalance + postCLPendingBalance`, so it does not change the rebase. The rebase stays bounded by the aggregate check of [LIP-39](./lip-39.md).

**`activatedBalance` stays bounded by construction.** `postCLPendingBalance` is not negative, so `activatedBalance <= preCLPendingBalance + deposits`. The oracle cannot report as activated more ETH than Lido has funded into the pending queue. The upper bound of the pending balance (`IncorrectTotalPendingBalance`, with `externalPendingBalanceCapEth`) does not change.

**The bounds that use `activatedBalance` become wider.** `maxPossibleActivatedBalance` bounds the increase of the validators balance and, with the consolidation allowance, the positive module deltas (the `grossPositiveModuleDeltas` invariant of LIP-39). Before, its activated part was at most about 59,648 ETH per day. Now it is at most the funded pending balance, which depends on the deposit volume and the length of the queue. A compromised oracle quorum can therefore report up to the whole funded pending balance as activated and attribute it to any modules. The CL total does not change, so stETH holders are not affected, but the balances of the modules are wrong until a correct report. A correct report then shows the hidden deposits in the pending balance again, and it fails `IncorrectTotalPendingBalance` until these deposits are activated on the consensus layer, so the misreport becomes visible.

**Oracle bugs that the limit caught.** The limit also detected a bug in the pending balance computation:

- *The oracle loses pending deposits.* The CL total decreases by the lost amount, and the decrease limits of LIP-39 handle it as a negative rebase. Before, the activation limit caught this only above about 59,648 ETH per day.
- *The oracle counts pending deposits as validators balance.* The CL total does not change, and no check catches it now. Before, it was caught only above the same amount. The effect is the same as the misattribution above.

**The attack no longer works.** The checks that remain accept a report with deposits credited without the churn. ETH credited to withdrawable validators is part of `activatedBalance`, so the validators balance increase and the module deltas stay within `maxPossibleActivatedBalance`. The sweep then moves this ETH to the withdrawal vault, as for any withdrawable validator.

## Known Issues

- `MAX_BATCHES_LENGTH` limits a report to 36 report periods of withdrawal requests. After a bunker mode longer than 36 reports, the backlog takes more than one report to finalize.
- Claims price each request at its own share rate and round down, so up to about 1 wei per finalized request stays in `lockedEtherAmount`, as before the upgrade.

## Links

- [core#2039](https://github.com/lidofinance/core/issues/2039), [core#2040](https://github.com/lidofinance/core/issues/2040), [core#850](https://github.com/lidofinance/core/issues/850), [core#803](https://github.com/lidofinance/core/issues/803), [core#1632](https://github.com/lidofinance/core/issues/1632): Withdrawal Queue issues
- [core#1947](https://github.com/lidofinance/core/issues/1947): deposit pause replay after an unpause
- [LIP-44](./lip-44.md)
- [LIP-39](./lip-39.md): Lean Oracle Rebase Sanity Check, which deploys the replacement `OracleReportSanityChecker`
- [LIP-35](./lip-35.md): balance-based accounting, which introduces the pending balance and the activation limit

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
