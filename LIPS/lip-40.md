---
lip: 40
title: "Timestamp-Based Frames in HashConsensus"
status: WIP
author: Raman Siamionau
discussions-to: <Create a new thread on https://research.lido.fi/ and drop the link here>
created: 2026-06-01
---

# LIP-40. Timestamp-Based Frames in HashConsensus

## Simple Summary

This proposal makes two changes to the `HashConsensus` oracle contracts and ships them in one redeployment:

1. **Timestamp-based frames.** Oracle frames are measured in seconds instead of slots and epochs, so frame lengths stay the same if Ethereum changes the slot duration ([EIP-7782](https://eips.ethereum.org/EIPS/eip-7782), [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)).
2. **DoS fix.** A single oracle member can no longer block consensus by submitting many different report hashes ([core#1379](https://github.com/lidofinance/core/issues/1379)).

## Abstract

We propose to:

- deploy new `HashConsensus` contracts, in [`lidofinance/core`](https://github.com/lidofinance/core) and in the separate oracle stack of [`lidofinance/staking-modules`](https://github.com/lidofinance/staking-modules), whose frames are configured in seconds and referenced by a timestamp (`refTimestamp`). The interface keeps every selector, so the contracts that read the frame reference keep working;
- cap the stored report variants of a frame at the committee size by reusing abandoned variants;
- upgrade `AccountingOracle`, the only consumer that does slot arithmetic with the reference. No other contract is upgraded;
- release a new version of the off-chain oracle ([`lidofinance/lido-oracle`](https://github.com/lidofinance/lido-oracle)) that resolves each frame's `refTimestamp` to a consensus-layer slot, builds reports on that slot and submits them under a new consensus version.

The proposal requires [LIP-39](./lip-39.md) and [LIP-45](./lip-45.md).

## Motivation

### Slot-time changes

Frames are configured in epochs today, so their length in seconds is `epochsPerFrame × slotsPerEpoch × secondsPerSlot`. [EIP-7782](https://eips.ethereum.org/EIPS/eip-7782) proposes 6-second slots and would halve every frame: the performance oracle period would drop from about 28 days to 14. [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) makes the slot duration configurable at runtime, so a slot-based frame could change length at any time. Frames in seconds do not depend on the slot duration at all.

### HashConsensus DoS

`HashConsensus` stores every distinct hash submitted in a frame in `_reportVariants`, and `submitReport` and `_isQuorumReached` loop over all of them. A member can submit any number of distinct hashes. With enough variants the loop no longer fits in the block gas limit, no member can submit, and quorum is never reached. One compromised key can then stop the accounting reports, and with them stETH rebases, withdrawal finalization and validator exit requests.

## Specification

### Part 1: Timestamp-based frames

#### Interface

The new `HashConsensus` keeps the ABI of the current one: every function, event and error keeps its name and selector. Only the meaning of the values changes:

| Value | Before | After |
|---|---|---|
| Frame reference: `refSlot` in `getCurrentFrame()`, `getConsensusState()`, `getMembers()`, `getFastLaneMembers()`, `submitReport(...)`, `IReportAsyncProcessor.submitConsensusReport(...)`, `discardConsensusReport(...)`, events and errors | Slot | `refTimestamp`, in seconds |
| `getInitialRefSlot()` | Slot | `initialTimestamp` |
| `initialEpoch` in `getFrameConfig()`, `updateInitialEpoch(...)` | Epoch | `initialTimestamp` |
| `epochsPerFrame` in `getFrameConfig()`, `setFrameConfig(...)` | Epochs | `secondsPerFrame` |
| `fastLaneLengthSlots` in `getFrameConfig()`, `setFrameConfig(...)`, `setFastLaneLengthSlots(...)` | Slots | `fastLaneSeconds` |
| Report processing deadline | Already a timestamp | Unchanged |

`getChainConfig()` keeps returning the legacy values (`slotsPerEpoch`, `secondsPerSlot`, `genesisTime`) as constants. `BaseOracle` checks them against its immutables when the consensus contract is set, and this keeps the check passing without an upgrade. Frame math does not use them, and they stop describing the chain once the slot duration changes.

A timestamp is always larger than any historical slot. Contracts that use the reference only as an increasing key (`BaseOracle`, `WithdrawalsOracle` ([LIP-38](./lip-38.md), formerly `ValidatorsExitBusOracle`), `FeeOracle`, `FeeDistributor`, `RefSlotCache`, `Lido`) therefore keep working unchanged.

#### Report data

The report fields named `refSlot` now carry the frame's `refTimestamp`, and `BaseOracle._checkConsensusData` checks them against the frame reference as today. The consensus-layer slot the report was built on is not stored on-chain. Off-chain verifiers resolve it from the timestamp with the same rule as the daemon.

`AccountingOracle` uses `refTimestamp` directly where it converts the reference to time today: `_getSlotTimestamp(refSlot)` and `timeElapsed = (refSlot − prevRefSlot) × SECONDS_PER_SLOT`. The value it passes to `LazyOracle.updateReportData` and `WithdrawalQueue` becomes `refTimestamp`, and its `getCurrentFrame()` returns `(refTimestamp, refTimestamp)`.

Using `refTimestamp` for time math instead of the resolved slot's own timestamp is safe. Time deltas can differ by less than one slot per report, and the error does not accumulate.

#### Oracle daemon: resolving the reference slot

The daemon takes the frame's `refTimestamp` and builds the report on the slot that starts at `refTimestamp`, or the last slot before it if none does. A missed slot is still valid, as today. The daemon waits until this slot is finalized, builds the whole report on its state and submits it with `submitReport(refTimestamp, hash, consensusVersion)`.

The daemon must take the slot schedule from the chain, not from constants, because the slot duration may change. If the schedule disagrees with real blocks, the daemon stops reporting and raises an alert instead of guessing. All members resolve the slot from the same finalized data, so members agree on the slot.

#### Migration

The new `HashConsensus` takes `secondsPerFrame` and `fastLaneSeconds` at initialization and derives the anchor from the legacy contract on-chain:

```
initialTimestamp = genesisTime + initialRefSlot × secondsPerSlot
```

using the legacy `getInitialRefSlot()` and `getChainConfig()`. The first timestamp-based frame then starts exactly where the last slot-based frame ends.

**The first frame is not reported again.** The first frame of the new contract, `ts(F)`, is frame `F` that the committee already reported through the legacy contract. The oracles that are not upgraded still store `F` as the last processed reference, and `ts(F) > F`, so they would accept a second report for it. The new `HashConsensus` does not collect reports for its first frame. The first report goes to `ts(F+1)`.

**`AccountingOracle` converts its stored references** with the same formula in its finalize-upgrade, reading the legacy `getChainConfig()` while it still points to the legacy contract: `LAST_PROCESSING_REF_SLOT`, `ConsensusReport.refSlot` and `ExtraDataProcessingState.refSlot`. Its first report then computes `timeElapsed` from two timestamps. The other oracles do no time math with the reference and keep their stored slots.

**Precondition.** The upgrade may be enacted only after the current frame is fully processed (`AccountingOracle` main and extra data, `WithdrawalsOracle`, every staking-module `FeeOracle`) and before the next frame's reference time. Otherwise the skipped first frame would lose a report. Two contracts that are not upgraded also rely on it:

- **`Lido` deposit nonce.** `Lido` keys `depositedNextReport` by `AccountingOracle.getCurrentFrame()`. At the upgrade the nonce changes from `F` to `ts(F)`, and deposits made under `F` count towards the next report. That is `F+1` if frame `F` is already reported, which is correct.
- **`RefSlotCache` keys** in `VaultHub` (`inOutDelta`, `badDebtToInternalize`). Old keys are slots and new keys are timestamps, so their order is kept and report `ts(F+1)` reads them correctly. A report for an unreported frame `ts(F)` would read changes made after `F` as if made before it.

#### Affected contracts

**`lidofinance/core`:**

| Contract | Change | Notes |
|---|---|---|
| `HashConsensus` | Redeploy | Frame math in seconds, same ABI. Carries the DoS fix (Part 2). |
| `AccountingOracle` | Upgrade | Time math uses `refTimestamp` directly, see [Report data](#report-data). Converts its stored references. |
| `BaseOracle`, `WithdrawalsOracle` | None | Use the reference only as an increasing key. The `getChainConfig()` check passes on the legacy values. |
| `VaultHub`, `LazyOracle`, `RefSlotCache` | None | The cache key is an opaque `uint48` read from `HashConsensus.getCurrentFrame()`. Keys become timestamps. |
| `Lido` | None | Uses `AccountingOracle.getCurrentFrame()` only as an opaque nonce. |
| `OracleReportSanityChecker`, `SecondOpinionOracle` | None | The versions from [LIP-39](./lip-39.md) use the reference only as a key, named `frameRef` by [LIP-45](./lip-45.md). The pre-LIP-39 checker does slot math and would need a redeploy. |

**`lidofinance/staking-modules`** keeps its own copy of the oracle contracts in `src/lib/base-oracle/` and runs separate `HashConsensus` instances for its fee oracles. The copy has both problems and is migrated together with core:

| Contract | Change | Notes |
|---|---|---|
| `HashConsensus` | Redeploy | Same frame math and same unbounded `_reportVariants`. Both fixes apply. |
| `BaseOracle`, `FeeOracle` (`CSFeeOracle` for CSM) | None | Use the reference only as an increasing key. |
| `FeeDistributor` | None | Its distribution history records the reference, which becomes a timestamp. Off-chain tooling that locates the CL state of a distribution resolves the slot from it. |
| `TwoPhaseFrameConfigUpdate` | Rewrite later | Converts between slots and epochs with `getChainConfig()`, so its results are wrong with seconds-based frames. The vote revokes its role. Until it is rewritten, frame config changes go through `setFrameConfig` directly. |

### Part 2: Bounded report variants

Each member has one live vote, so at most committee-size variants have non-zero support. A variant whose support drops to zero is abandoned. Instead of always appending a new variant, `submitReport` reuses the first abandoned one and grows the array only when none exists.

`_reportVariantsLength`, and every loop over the variants, is now capped at the committee size. Other behavior is unchanged: resubmitting the same hash reverts with `DuplicateReport`, and a new hash moves the member's vote and calls `discardConsensusReport` if consensus drops below quorum. The same fix applies to the staking-modules copy.

## Security Considerations

**DoS fix.** However many hashes a member submits, only its latest hash has support, and abandoned variants are reused. The cost of `submitReport` and `_isQuorumReached` is bounded by the committee size. A member can still switch between hashes and delay a stable majority, but with the 5-of-9 quorum one member cannot prevent quorum if the honest members agree.

**Migration.** The first timestamp-based frame is anchored on-chain to the legacy contract, so there is no gap or overlap, and it is not reported twice. `AccountingOracle` converts its stored references, so no time math mixes slots and timestamps. The upgrade script enforces the precondition that the current frame is fully processed; enacting earlier would lose a report and misattribute `Lido` deposits and `VaultHub` cache values.

**Same ABI, new units.** A caller that still assumes slots and epochs gets no error. A governance script calling `setFrameConfig(225, ...)` would set a 225-second frame instead of a 24-hour one, and an integration reading `getCurrentFrame()` or `getFrameConfig()` would get timestamps and seconds. Governance tooling and the oracle daemon are updated in this release, and external integrators must be notified before the vote.

**Reference slot.** The consensus-layer slot a report was built on is not checked on-chain. It relies on the same quorum as every other report field. Daemons stop reporting when their slot schedule disagrees with real block timestamps.

## Links

- EIP-7782 (6-second slots): https://eips.ethereum.org/EIPS/eip-7782
- EIP-8198 (runtime-configurable slot duration): https://eips.ethereum.org/EIPS/eip-8198
- HashConsensus DoS issue: https://github.com/lidofinance/core/issues/1379

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- my clock
    _.-""""-._
  .'          '.
:    _     _  _  ;
| | |_| o | | _| |  
| |  _| o |_| _| :
:                :
  '.  _...._  .'
    '"-....-"'
-->

