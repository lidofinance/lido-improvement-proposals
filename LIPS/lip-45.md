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

This proposal fixes several known issues in the Lido core contracts and the off-chain oracle. None of them lets anyone take funds. Three of them let a third party delay the daily oracle report or deposits, and one of them leaves a small amount of ETH locked in the withdrawal queue for good.

The proposal makes four changes:

1. **Withdrawal Queue.** Finalization batches follow report periods, and the queue locks exactly the ETH that the finalized requests can claim, up to about 1 wei of rounding per request. The proposal also fixes three smaller bugs: a resumed `calculateFinalizationBatches` call with a spent budget reverts with `InvalidState`, a front-run `permit` makes a withdrawal request revert, and `findCheckpointHints` reverts after one request that it cannot find.
2. **Keys read on-chain by the oracle.** The oracle reads the used validator keys from the staking module contracts at the reference block instead of from Keys API. The keys and the node operators then come from the same block, and the oracle no longer depends on Keys API.
3. **Deposit pause replay.** After the DAO unpauses deposits, anyone can submit the guardian's earlier pause signature again and pause deposits for up to the validity period of the signature. An unpause now revokes all earlier pause signatures.
4. **Oracle cleanup after Gloas.** [LIP-43](./lip-43.md) keeps a pre-Gloas path in the oracle next to the Gloas one. Once no report can read a pre-Gloas slot, an oracle release removes the pre-Gloas path and fails on a pre-Gloas slot instead of computing the report the old way.

## Abstract

We propose to:

- upgrade `WithdrawalQueueERC721` to a new implementation in which `calculateFinalizationBatches` builds one batch per report period and charges the budget with the exact `prefinalize` price ([core#2048](https://github.com/lidofinance/core/pull/2048));
- switch every module of `lido-oracle` from Keys API to on-chain reads of the used keys at the reference block ([lido-oracle#1126](https://github.com/lidofinance/lido-oracle/pull/1126)), and make the oracle fail on a used key whose node operator does not exist at the reference block;
- make `DepositSecurityModule.unpauseDeposits` revoke the pause intents for earlier blocks ([core#2052](https://github.com/lidofinance/core/pull/2052)). The fix is part of the new `DepositSecurityModule` that [LIP-44](./lip-44.md) deploys;
- once the release condition holds (see [Oracle cleanup after Gloas](#oracle-cleanup-after-gloas)), release a version of `lido-oracle` without the pre-Gloas path of [LIP-43](./lip-43.md).

The change requires a DAO vote, which upgrades `WithdrawalQueueERC721`. The on-chain key reads and the oracle cleanup after Gloas are off-chain releases.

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

This was reported through the Lido bug bounty program. An attacker pre-deposits 1 ETH to its own key with the Lido withdrawal credentials. Right after the reference block, the attacker creates a new operator in a permissionless module with this key, and Lido deposits to it. The Keys API snapshot is newer than the reference block, so the key is used and the validator counts towards `clValidatorsBalanceGwei`. The operator does not exist at the reference block, so `get_lido_validators_by_node_operators` drops the validator with a warning and its balance is missing from `validatorBalancesGweiByStakingModule`. The report fails `InconsistentValidatorsBalanceByModule`, and the committee has to agree on corrected data before the deadline, or the frame is missed.

The root cause is that the oracle mixes data from two blocks. Keys API is also an off-chain service that every oracle operator has to run and keep in sync with the execution client, and its availability is one more condition for a report.

### Deposit pause replay

A guardian pauses deposits with `pauseDeposits(blockNumber, sig)`, where `sig` signs the pause message for `blockNumber`. Anyone can relay the signature, and the DSM accepts it while `block.number - blockNumber <= pauseIntentValidityPeriodBlocks`. The DSM does not record which pause intents it has already accepted, and `unpauseDeposits` only clears the flag ([core#1947](https://github.com/lidofinance/core/issues/1947)).

The pause signature becomes public when it is relayed. After the incident is resolved and the DAO unpauses deposits, anyone can submit the same signature again while it is still valid and pause deposits again. With the current validity period of 6,646 blocks (about 22 hours), a third party can keep the deposits paused for most of a day after each unpause, unless the DAO first shortens the validity period.

## Specification

### Withdrawal Queue

We propose a new implementation of `WithdrawalQueueERC721` with the changes of [core#2048](https://github.com/lidofinance/core/pull/2048). The external interface does not change.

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

#### Overview

Every module of `lido-oracle` (accounting, ejector and the performance oracles of the staking modules) reads the used validator keys from the staking module contracts through the execution client, at the block hash of the reference block. Node operators, keys and the other contract state of a report then come from the same block. Keys API is no longer used by the oracle. Other services that use Keys API, such as the depositor bot and the council daemon, are out of scope.

#### Reads

At the reference block hash, for each staking module returned by `StakingRouter`:

1. `getNodeOperatorsCount()`, then `getNodeOperatorSummary(id)` for each operator, which gives `totalDepositedValidators`.
2. The keys with indices `[0, totalDepositedValidators)` of each operator: `getSigningKeys(id, start, count)` on `NodeOperatorsRegistry` modules (Curated v1, SDVT), `getSigningKeysWithSignatures(id, start, count)` on CSM-like modules (CSM, CSM `0x02`, Curated v2). The module type is detected with `getType()`.

A key is used if its index is below `totalDepositedValidators`. Modules never decrease this counter and never change keys in this range.

The reads are split by gas and by return data size, packed into Multicall3 `aggregate3` calls and sent in parallel. A call that the node rejects is retried in two halves. All of the about 0.5M mainnet keys take about 10 seconds on Geth and Reth. The oracle already reads contracts at the reference block, and, in the safe border search of the accounting oracle, at the last slots of past frames. The requirements for the execution node therefore do not change, but each step of this search now also reads all used keys at an older block.

#### Configuration

| Variable | Description | Default |
|---|---|---|
| `ONCHAIN_KEYS_WORKERS` | parallel reads | `16` |
| `ONCHAIN_KEYS_USE_MULTICALL` | pack reads into Multicall3 calls | `true` |
| `MULTICALL3_ADDRESS` | Multicall3 address | `0xcA11bde05977b3631167028862bE2a173976CA11` |
| `ONCHAIN_KEYS_CALL_GAS_LIMIT` | gas limit of one call | `25000000` |
| `ONCHAIN_KEYS_CALL_RETURN_BYTES_LIMIT` | return data limit of one call, in bytes | `100000` |

The oracle has no Keys API source and no fallback to it. `KEYS_API_URI` is no longer used. If the execution client cannot serve the reads, the oracle retries and does not submit a report, as with any other contract read.

#### Unknown node operators

`get_lido_validators_by_node_operators` raises an exception instead of logging a warning when a used key belongs to a node operator that does not exist at the reference block. With keys read at the reference block this cannot happen, so the exception marks inconsistent data and stops the oracle from building a report that the contract rejects.

#### Pre-deposited keys

[lido-oracle#978](https://github.com/lidofinance/lido-oracle/pull/978) allows the consensus layer to be ahead of the reference block: a third party can deposit to a vetted key before Lido does. With keys read at the reference block, such a key is not used yet, so its validator is not a Lido validator in this report: it is counted neither in `clValidatorsBalanceGwei` nor in any module. It becomes a Lido validator in the first report whose reference block includes Lido's deposit. `_validate_total_validators_count` still holds, because the deposited validators count is read at the same block.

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

The DSM is not upgradable. The fix is part of the new `DepositSecurityModule` that [LIP-44](./lip-44.md) deploys ([core#2052](https://github.com/lidofinance/core/pull/2052) targets the LIP-44 branch), and this LIP does not deploy a DSM of its own. The last unpause block is `0` after the deployment, so the DSM accepts the same pause intents as before until the first unpause.

### Oracle cleanup after Gloas

[LIP-43](./lip-43.md) keeps the pre-Gloas path in the oracle, so that a report with a pre-Gloas reference slot can still be built after the activation. An oracle release removes this path once the release condition holds.

**Release condition.** Both of the following hold:

- every oracle module (accounting, ejector and the performance oracles of the staking modules) has submitted its first report with a reference slot at or after the Gloas activation slot;
- the last finalized withdrawal request was created at or after the Gloas activation slot.

After that, each later frame starts after the activation. The safe border search of the accounting oracle reads the states of past frames back to the last finalized withdrawal request, so it also reads only post-Gloas slots. No report then needs a pre-Gloas slot.

**Removed.** Everything that the oracle needs to build a report for a pre-Gloas slot: the pre-Gloas paths of LIP-43, the selection between the two paths, and the fork detection that the selection relies on.

**A pre-Gloas slot.** If the oracle has to read a pre-Gloas slot, it fails with an error and does not build the report.

### Upgradability

- `WithdrawalQueueERC721` is behind `OssifiableProxy`. The DAO vote upgrades its implementation.
- The oracle reads keys on-chain with no change to the report, so the consensus version of `AccountingOracle` does not change.
- `DepositSecurityModule` is not upgradable. The fix ships in the DSM that LIP-44 deploys, see [DepositSecurityModule](#depositsecuritymodule).
- The vote does not change the storage layout of `WithdrawalQueueERC721`.
- The oracle cleanup after Gloas is an off-chain release. Reports after the release condition are the same as before, so the consensus versions do not change.

## Rationale

**Why one batch per report period.** The side of the line is a property of the report period, not of a single request: one rounded-down request can be on the other side. A batch of one period is never mixed, so `prefinalize` and claims price it the same way, up to rounding. Merging periods of the same side saves batches but needs the side of each request, which is what goes wrong. The cost is that one report can finalize at most 36 report periods. This matters only if finalization falls behind by more than 36 reports, for example after a long bunker mode. The next reports then finalize the rest at 36 periods per report.

**Why the view charges the batch price growth.** The view and `prefinalize` then use the same function on the same ranges, so they cannot disagree, including in rounding. A margin per request only hides the difference.

**Why the oracle reads keys on-chain.** Reading everything at the reference block removes the whole class of bugs in which two sources describe different blocks, not only the case that was reported. The suggested alternative, to build per-module balances from the same validator set as the total, makes the report consistent but attributes the validator to a module by an operator that does not exist at the reference block. On-chain reads also remove Keys API as a dependency and a trusted service of the oracle, and they take about 10 seconds.

**Why an unpause revokes intents by block.** Storing one block number invalidates every earlier intent at once and needs no change to the signed message or to the council daemon. The alternative, to mark each accepted signature as used, does not stop an intent that was signed but not relayed before the unpause, and it lets a guardian's other valid intents pause deposits again.

**Why remove the pre-Gloas path instead of keeping it.** After the release condition holds, the pre-Gloas path has no input on mainnet, but it still runs when the node reports a wrong fork epoch, and then it builds a report from the wrong block and with the wrong churn. Failing on a pre-Gloas slot turns this into a missed report that the operator can see, and the whole fork detection that it depends on goes away. The cleanup waits for the release condition so that no report is left that only the old release can build.

## Security Considerations

### Withdrawal Queue

The new implementation changes the batching of a view and the shared pricing helper. `prefinalize` and claims produce the same results as before for batches that do not mix nominal and discounted requests. The lock cannot exceed the budget that the view charged, so a report built from the view cannot revert in `finalize` for this reason. The `permit` fallback accepts a call only with an allowance that covers the request, so it grants no new spending rights.

### On-chain keys

The oracle trusts the execution client for the keys, as it already does for all other contract state. A key that is used at the reference block cannot change, so the set of keys is final for the report. The oracle checks the result for duplicate keys. Without a fallback, the execution client is the only source of keys: an execution client that cannot serve historical `eth_call` at the reference block stops the oracle, as it would for any other contract read. Before the release, the reads are tested on every execution client that the oracle members run, both at a recent block and at a block as old as the safe border search can read.

### Deposit pause

The fix only adds a revert to `pauseDeposits`. A guardian can always pause with an intent for the current block, so the fix does not delay an emergency pause. An intent signed before an unpause but not yet relayed is rejected after the unpause. This is the intended effect: the DAO decided to resume deposits after that block, and a guardian who still sees the problem signs a new intent.

## Known Issues

- `MAX_BATCHES_LENGTH` limits a report to 36 report periods of withdrawal requests. After a bunker mode longer than 36 reports, the backlog takes more than one report to finalize.
- Claims price each request at its own share rate and round down, so up to about 1 wei per finalized request stays in `lockedEtherAmount`, as before the upgrade.
- Until the upgrade, the oracle uses the current `calculateFinalizationBatches`, so [core#2039](https://github.com/lidofinance/core/issues/2039) and [core#2040](https://github.com/lidofinance/core/issues/2040) stay open.

## Links

- [core#2048](https://github.com/lidofinance/core/pull/2048): WithdrawalQueue: batch by report period and charge the exact finalization price
- [core#2039](https://github.com/lidofinance/core/issues/2039), [core#2040](https://github.com/lidofinance/core/issues/2040), [core#850](https://github.com/lidofinance/core/issues/850), [core#803](https://github.com/lidofinance/core/issues/803), [core#1632](https://github.com/lidofinance/core/issues/1632)
- [core#2052](https://github.com/lidofinance/core/pull/2052): DepositSecurityModule: revoke pause intents on unpause, fixes [core#1947](https://github.com/lidofinance/core/issues/1947)
- [lido-oracle#1126](https://github.com/lidofinance/lido-oracle/pull/1126): read used keys onchain without Keys API
- [LIP-43](./lip-43.md): Glamsterdam hardfork support, which keeps the pre-Gloas path that the oracle cleanup removes
- [LIP-44](./lip-44.md)

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
