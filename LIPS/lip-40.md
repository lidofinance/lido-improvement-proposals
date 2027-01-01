---
lip: 40
title: "Timestamp-Based Frames in HashConsensus"
status: WIP
author: Raman Siamionau
discussions-to: <Create a new thread on https://research.lido.fi/ and drop the link here>
created: 2026-06-01
---

## Simple Summary

This proposal bundles two related improvements to Lido's `HashConsensus` oracle stack into a single release:

1. **Timestamp-based oracle frames** — replaces slot/epoch-based frame logic in `HashConsensus` with wall-clock seconds, so oracle frame lengths stay stable across future Ethereum hardforks that change slot duration, including runtime-configurable slot duration ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) "Quick Slots").
2. **HashConsensus DoS fix** — a smaller hardening change shipped in the same redeployment: it closes a known denial-of-service vector in `HashConsensus` by bounding the number of stored report variants per frame ([`lidofinance/core#1379`](https://github.com/lidofinance/core/issues/1379)).

## Abstract

This upgrade abstracts oracle frame logic away from slots and epochs so that future Ethereum consensus-layer timing changes do not disrupt the protocol, and at the same time hardens `HashConsensus` against a denial-of-service vector.

We propose to change the `HashConsensus` contract design ([`lidofinance/core`](https://github.com/lidofinance/core)) to express all frame logic in wall-clock seconds (`secondsPerFrame`, `fastLaneSeconds`, `initialTimestamp`, `refTimestamp`) instead of epoch- and slot-based parameters. This decouples oracle frame durations from Ethereum's consensus-layer slot timing and future-proofs oracle operation against changes such as [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) "Quick Slots". The same redeployment also closes a denial-of-service vector in `HashConsensus`: a member can no longer inflate the report-variant array with distinct hashes, because abandoned variant slots are reused, capping the array — and every loop over it — at the committee size, eliminating the unbounded iteration that enables the attack.

Concretely, we propose to deploy updated `HashConsensus` instances and migrate every contract that consumes their frame reference, both in `lidofinance/core` and in the separately-deployed oracle stack of the staking modules ([`lidofinance/staking-modules`](https://github.com/lidofinance/staking-modules)). Because both changes land in the same redeployed contract, the seconds-based frame rewrite and the DoS fix ship together — amortizing the audit, deployment, and operator-coordination effort across both.

## Motivation

### Ethereum slot-time changes (EIP-7782, EIP-8198)

Ethereum's consensus-layer slot timing is in flux. Competing proposals such as [EIP-7782](https://eips.ethereum.org/EIPS/eip-7782) (12 s → 6 s) and [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) ("Quick Slots", 12 s → 8 s) would reduce slot duration and, consequently, halve or otherwise shorten the duration of all oracle frames currently configured in epochs. Under EIP-7782, for example, performance oracle reporting periods would shrink from roughly 28 days to 14 days, disrupting downstream protocol assumptions.

EIP-8198 goes further by making slot duration a runtime-configurable parameter rather than a hardcoded constant, with the value expected to be tuned iteratively across devnets. Any frame logic anchored to `slotsPerEpoch × secondsPerSlot` is therefore not just fragile across a single hardfork but perpetually exposed to re-tuning. Migrating frame configuration from `epochsPerFrame` to `secondsPerFrame` removes the slot dependency entirely, making frame duration invariant to any present or future slot-timing change.

### HashConsensus DoS weakness

The current `HashConsensus` contract stores every unique report hash submitted by any oracle member in a per-frame array (`_reportVariants` / `_reportVariantsLength`). Consensus is determined by iterating the full array. Because a single oracle member can submit an unlimited number of distinct hashes, a member can inflate this array, making each subsequent `submitReport` and `_isQuorumReached` call more expensive — the iteration cost grows with every additional report variant stored. This exposes an attack vector in which a single compromised key can block reports from being completely delivered.

The attack works by submitting so many alternative report variants that iterating over them no longer fits within a single transaction's gas limit. At that point report submission can no longer be completed in one transaction and quorum can no longer be reached. The practical consequence is a halt of oracle reporting: for as long as the attack is sustained, `HashConsensus` cannot reach consensus and the protocol cannot process the accounting reports that drive stETH rebases, withdrawal request finalization, and validator exit requests. The DoS therefore degrades core protocol operation, not merely the `HashConsensus` contract in isolation.

## Specification

### Overview

The release consists of modifications to the `HashConsensus` contract and related contracts — in both `lidofinance/core` and the separately-deployed oracle stack in `lidofinance/staking-modules` — to switch to seconds-based frames and fix the DoS vulnerability.

### Rationale

**Why the two changes ship as one release.** The seconds-based frame rewrite and the DoS fix both land in the same redeployed `HashConsensus` contract. Bundling them into a single release amortizes the audit, deployment, and operator-coordination effort, and avoids redeploying `HashConsensus` (and repointing its consumers) twice.

### Technical Specification

---

#### Part 1: HashConsensus — Timestamp-Based Frames

##### Motivation

See [Ethereum slot-time changes](#ethereum-slot-time-changes-eip-7782-eip-8198). Oracle frame lengths are currently expressed as `epochsPerFrame`, which translates to seconds via `epochsPerFrame × slotsPerEpoch × secondsPerSlot`; any change to slot or epoch timing alters the wall-clock duration of every frame. Rather than re-tune `epochsPerFrame` for each potential change, frames are expressed directly in wall-clock seconds (`secondsPerFrame`).

##### Interface Modifications

###### `IReportAsyncProcessor` (implemented by `BaseOracle`, and therefore by `AccountingOracle` and `ValidatorsExitBusOracle`; the staking modules run a separate forked copy — see Affected Contracts below)

```diff
 interface IReportAsyncProcessor {
     function submitConsensusReport(
         bytes32 _report,
-        uint256 _refSlot,
+        uint256 _refTimestamp,
         uint256 _deadline
     ) external;

-    function discardConsensusReport(uint256 _refSlot) external;
+    function discardConsensusReport(uint256 _refTimestamp) external;
 }
```

Existing implementations receive a `uint256` regardless, and because `refTimestamp` values are numerically larger than any historical `refSlot`, monotonicity checks (e.g. "must be greater than the last processed value") keep holding across the migration. Logic that interprets the value *semantically* as a slot number (time deltas, slot→time conversions) does not, and is updated in this release — see `AccountingOracle` under Affected Contracts and the stored-reference conversion under Migration Path.

###### View Functions

```diff
-function getFrameConfig() external view returns (
-    uint256 initialEpoch,
-    uint256 epochsPerFrame,
-    uint256 fastLaneLengthSlots
-);
+function getFrameConfigV2() external view returns (
+    uint256 initialTimestamp,
+    uint256 secondsPerFrame,
+    uint256 fastLaneSeconds
+);
-function getCurrentFrame() external view returns (
-    uint256 refSlot,
-    uint256 reportProcessingDeadlineSlot
-);
+function getCurrentFrameV2() external view returns (
+    uint256 refTimestamp,
+    uint256 reportProcessingDeadlineTimestamp
+);
-function getMembers() external view returns (
-    address[] memory addresses,
-    uint256[] memory lastReportedRefSlots
-);
+function getMembersV2() external view returns (
+    address[] memory addresses,
+    uint256[] memory lastReportedRefTimestamps
+);
-function getFastLaneMembers() external view returns (
-    address[] memory addresses,
-    uint256[] memory lastReportedRefSlots
-);
+function getFastLaneMembersV2() external view returns (
+    address[] memory addresses,
+    uint256[] memory lastReportedRefTimestamps
+);
-function getConsensusState() external view returns (
-    uint256 refSlot,
-    bytes32 consensusReport,
-    bool isReportProcessing
-);
+function getConsensusStateV2() external view returns (
+    uint256 refTimestamp,
+    bytes32 consensusReport,
+    bool isReportProcessing
+);
```

**Why the `V2` suffix.** Each of these view getters changes its return **semantics** from slots/epochs to timestamps, so it is given a `V2` name to change its selector. If the name were kept, the selector would be identical (the getters take no arguments) and an out-of-protocol caller of e.g. `getFrameConfig()` would keep compiling and silently receive a timestamp where it expected an epoch — the most dangerous outcome.

###### `MemberConsensusState` Struct

```diff
 struct MemberConsensusState {
-    uint256 currentFrameRefSlot;
+    uint256 currentFrameRefTimestamp;
     bytes32 currentFrameConsensusReport;
     bool    isMember;
     bool    isFastLane;
     bool    canReport;
-    uint256 lastMemberReportRefSlot;
+    uint256 lastMemberReportTimestamp;
     bytes32 currentFrameMemberReport;
 }
```

###### Setter / Admin Functions

```diff
-function setFrameConfig(uint256 epochsPerFrame, uint256 fastLaneLengthSlots) external;
-function submitReport(uint256 slot, bytes32 report, uint256 consensusVersion) external;
-function updateInitialEpoch(uint256 initialEpoch) external;
-function setFastLaneLengthSlots(uint256 fastLaneLengthSlots) external;
+function setFrameConfigV2(uint256 secondsPerFrame, uint256 fastLaneSeconds) external;
+function submitReportV2(uint256 refTimestamp, bytes32 report, uint256 consensusVersion) external;
+function updateInitialTimestamp(uint256 initialTimestamp) external;
+function setFastLaneSeconds(uint256 fastLaneSeconds) external;
```

**Every setter changes its selector.** As with the view getters, any function whose argument units change gets a new name, so that a caller still using the old ABI reverts instead of being misinterpreted:

- `setFrameConfig` → `setFrameConfigV2`. Under the old selector, a governance script passing a legacy value such as `epochsPerFrame = 225` would silently configure a 225-second frame instead of a ~24-hour one.
- `submitReport` → `submitReportV2`. A stale daemon passing a slot would already revert (no frame has a slot number as its `refTimestamp`), but the error would be a confusing "unexpected reference" instead of a clear "unknown function".
- `updateInitialEpoch` → `updateInitialTimestamp` and `setFastLaneLengthSlots` → `setFastLaneSeconds` are renamed to state the new unit.

All callers are known and in-protocol (governance tooling, the oracle daemon, simulation and monitoring harnesses), and they are updated in this release anyway, so the new selectors add little work.

###### Replaced Function

The initial reference point is not dropped. It is now a timestamp, and the getter is renamed to match:

```diff
-function getInitialRefSlot() external view returns (uint256);
+function getInitialTimestamp() external view returns (uint256);
```

###### Removed Function

```diff
-// No longer required for frame math under seconds-based frames:
-function getChainConfig() external view returns (
-    uint256 slotsPerEpoch,
-    uint256 secondsPerSlot,
-    uint256 genesisTime
-);
```

`getChainConfig()` is dropped because frame math no longer depends on chain config. A `secondsPerSlot` exposed by the contract would also be misleading once slot duration can change at runtime (EIP-8198). All in-protocol consumers of both functions move to the timestamp-based interface in this release.

**Note — external consumers.** `getInitialRefSlot()` and `getChainConfig()` are public view methods that out-of-protocol integrations (block explorers, dashboards, indexers, analytics, third-party contracts) may read. Removing them is a breaking ABI change beyond Lido's own codebase. Before removal, external dependents must be researched and integrators notified in advance so they can move to the timestamp-based equivalents. If that research finds hard external dependencies that cannot migrate in time, keeping the two methods as thin read-only compatibility shims should be considered instead.

##### Events and Errors

All events and custom errors that reference `refSlot`, `slot`, `epoch`, `epochsPerFrame`, `fastLaneLengthSlots`, or `initialEpoch` must be updated to their timestamp-based equivalents. Off-chain services that parse these events (oracle daemons, indexers, monitoring tools) will require corresponding updates before or at the time of contract upgrading.

##### Off-Chain Oracle Daemon — Resolving `refTimestamp` to a Reference Slot

On-chain the frame is now anchored to a wall-clock `refTimestamp`, but an oracle report is still built against the consensus-layer state at a concrete **slot**. The daemon must therefore resolve the frame's `refTimestamp` to a reference slot before assembling a report:

1. **Read the frame reference.** Fetch `refTimestamp` from `HashConsensus.getCurrentFrameV2()`.
2. **Resolve it to a slot.** If a slot boundary falls exactly on `refTimestamp` — `(refTimestamp − genesisTime) % secondsPerSlot == 0` — that slot is the reference slot. If no slot lands exactly on `refTimestamp`, the daemon takes the **latest slot at or before `refTimestamp`** (the previous slot):

   ```
   refSlot = (refTimestamp − genesisTime) // secondsPerSlot   # `//` means integer division (floor)
   ```

   The formula above assumes a single, constant slot duration (`genesisTime`/`secondsPerSlot` from the beacon-chain spec), which holds only while the chain has never changed its slot time. A slot-timing change does **not** renumber past slots: slot numbers stay continuous and monotonic, and only the number of seconds each slot spans changes, from the fork onward. The timestamp→slot mapping therefore becomes **piecewise** — slots before the fork are spaced by the old duration, slots after it by the new one, joined at the fork's (slot, timestamp) anchor. EIP-7782 introduces a single such breakpoint (two eras, e.g. 12 s before and 6 s after); EIP-8198 lets the duration be reconfigured repeatedly, i.e. many breakpoints. In either case the daemon must map `refTimestamp` using the slot duration in effect for the era that contains it — walking the schedule of `(anchor slot, anchor timestamp, secondsPerSlot)` segments — rather than dividing by one global constant; the single-constant formula above is just the special case of a chain with no breakpoints yet. The invariant that must hold regardless of the adopted EIP is "resolve to the latest slot at or before `refTimestamp`"; only the arithmetic that maps timestamps to slots changes.

3. **Build the entire report on that single slot.**
4. **Reference that slot in the report.** The report still carries the resolved `refSlot` so that every consumer and verifier can confirm the whole report was built against the same slot.
5. **Submit it.** Call `submitReportV2(refTimestamp, hash, consensusVersion)` with the frame's `refTimestamp`, not the resolved slot.

##### Migration Path

The new `HashConsensus` contract is initialized through a finalize-upgrade method that receives the full seconds-based frame configuration (`secondsPerFrame`, `fastLaneSeconds`). Rather than passing `initialTimestamp` in by hand, the method derives it on-chain from the legacy contract: it reads the old `getInitialRefSlot()` and `getChainConfig()` and computes

```
initialTimestamp = genesisTime + initialRefSlot × secondsPerSlot
```

i.e. the wall-clock timestamp of the legacy initial reference slot. Deriving the anchor on-chain from the contract being replaced guarantees the timestamp-based frame boundary lines up exactly with the legacy slot-based boundary, eliminating the risk that an off-chain miscalculation introduces a reporting gap or overlap at the migration point. The `BaseOracle` initialization flow that currently calls `getInitialRefSlot()` will call `getInitialTimestamp()` instead.

Each oracle's finalize-upgrade converts its stored slot-valued references (e.g. `BaseOracle`'s last processing reference and `AccountingOracle`'s previous report reference) to timestamps with the same legacy `genesisTime + slot × secondsPerSlot` formula. After that, every stored and incoming reference is a timestamp, so the first post-migration report computes `timeElapsed` as a plain timestamp difference with no mixed units.

##### Affected Contracts and Migration Scope

The slot-to-timestamp migration touches two independent codebases, each with its own deployed `HashConsensus` instance. Because the `refSlot`/`refTimestamp` value is treated as an opaque, monotonically increasing reference by almost every consumer, most call sites need only an interface/name update; the only places requiring real logic changes are the frame math inside `HashConsensus` and the handful of sites that interpret the reference value *semantically as a slot number*.

**`lidofinance/core`:**

| Contract                                             | Change type                                                | Notes                                                                                                                                                                                                                                                                                                                                                                   |
|------------------------------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `HashConsensus.sol`                                  | Upgrade required                                           | The full frame engine: `FrameConfig`/`ConsensusFrame`, all epoch/slot frame math, `_submitReport` deadline and fast-lane comparisons, the seconds-based config setters, and the removal of `getChainConfig()` / renaming of `getInitialRefSlot()`. Also carries the bounded-storage DoS fix (Part 2).                                                                   |
| `BaseOracle.sol`                                     | Upgrade required                                           | `ConsensusReport.refSlot` → `refTimestamp`; the `IReportAsyncProcessor` implementation and `_getCurrentRefSlot()` are opaque pass-through (rename only). Its two consensus calls change: the `getChainConfig()` consistency check is dropped/repointed, and `getInitialRefSlot()` → `getInitialTimestamp()`.                                                            |
| `AccountingOracle.sol`                               | Upgrade required                                           | Interprets the reference as a slot: the `_getSlotTimestamp(slot)` helper computes `GENESIS_TIME + slot * SECONDS_PER_SLOT`, and `timeElapsed = (data.refSlot − prevRefSlot) * SECONDS_PER_SLOT`. With a timestamp reference these become identities (the value is already a timestamp, the delta already in seconds), or `onOracleReport` and exit-time math silently corrupt. The immutable `SECONDS_PER_SLOT` must not survive in any time math: once slot duration is runtime-configurable (EIP-8198), a constant baked in at deploy time goes stale. Any slot↔time conversion still needed on-chain must not rely on an immutable slot duration. |
| `ValidatorsExitBusOracle.sol`                        | Rename                                                     | `DataProcessingState.refSlot` + an equality check; opaque pass-through.                                                                                                                                                                                                                                                                                                 |
| `RefSlotCache.sol`, `VaultHub.sol`, `LazyOracle.sol` | Upgrade required                                           | Use the frame reference purely as an opaque `uint48` cache key (no slot arithmetic), so they are functionally unaffected — but the call site must move from the removed `getCurrentFrame()` to `getCurrentFrameV2()`, so they must be updated/redeployed. The cached value simply becomes a timestamp. `ILazyOracle._vaultsDataRefSlot` is a parameter rename.          |
| `OracleReportSanityChecker.sol`                      | Upgrade required (for second-opinion-oracle compatibility) | Uses `refSlot` to align the second-opinion-oracle report with the accounting report during a negative rebase. Only needed if the second-opinion oracle is connected to the protocol; otherwise the change can be skipped.                                                                                                                                               |

**`lidofinance/staking-modules`:** the staking modules do **not** depend on `core`'s `HashConsensus`; they vendor their own copies under `src/lib/base-oracle/` and run **separate deployed `HashConsensus` instances** for their fee oracles (`src/FeeOracle.sol`, deployed for CSM as `CSFeeOracle`). That fork carries the same two problems and must be migrated in lock-step (own PR, own deployment):

| Contract                                    | Change type      | Notes                                                                                                                                                                           |
|---------------------------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `HashConsensus.sol` (staking modules)       | Upgrade required | Identical epoch/slot frame math **and** the same unbounded `_reportVariants` storage — so the staking-module fee oracles are independently exposed to the same DoS. Both fixes apply here too. |
| `BaseOracle.sol` (staking modules)          | Upgrade required | Same `getChainConfig()` / `getInitialRefSlot()` calls and `ConsensusReport.refSlot` as core's `BaseOracle`.                                                                     |
| `FeeOracle.sol` (deployed as `CSFeeOracle`) | Rename           | Passes `data.refSlot` through only (no slot arithmetic) — easier than `core`'s `AccountingOracle`.                                                                              |
| `TwoPhaseFrameConfigUpdate.sol`             | Upgrade required | Frame-config update utility tied to `setFrameConfig`; updated for the seconds-based config.                                                                                     |

Because the staking-modules contracts are a separate fork with their own deployment, the `core` changes do not propagate to them automatically. They are in scope of this proposal and must be deployed together with the `core` changes so that every staking-module fee oracle receives the DoS fix and the timestamp migration at the same time rather than being left exposed.

**Dual Governance.** Dual Governance references `ValidatorsExitBusOracle` only by address, reading its pause state as a registered sealable (a tiebreaker sealable withdrawal blocker). Since VEBO stays behind its existing proxy (its address is preserved) and its pause mechanism is unaffected by this migration, no change to Dual Governance is required and the sealable wiring continues to work unchanged.

---

#### Part 2: HashConsensus — Bounded Report Variant Storage

The DoS comes from the unbounded `_reportVariants` array: a member submitting many distinct hashes grows it without limit, so the loops over it (`submitReport`'s hash lookup and `_isQuorumReached`) become arbitrarily expensive.

With the fix, each member has exactly one live vote, so at most committee-size variants ever have non-zero support; switching hashes decrements the old variant's support, and a slot at zero support is abandoned. Instead of always appending a new variant, the contract reuses an abandoned slot when one exists and only grows the array when every slot is still live:

```diff
 uint64 varIndex = 0;
+uint64 reuseIndex = type(uint64).max;  // first abandoned (support == 0) slot, if any
 while (varIndex < variantsLength && _reportVariants[varIndex].hash != report) {
+    if (reuseIndex == type(uint64).max && _reportVariants[varIndex].support == 0) {
+        reuseIndex = varIndex;
+    }
     ++varIndex;
 }
 ...
 } else {  // new hash
+    if (reuseIndex != type(uint64).max) varIndex = reuseIndex;  // reuse abandoned slot
+    else _reportVariantsLength = ++variantsLength;              // otherwise grow
     support = 1;
     _reportVariants[varIndex] = ReportVariant({hash: report, support: 1});
-    _reportVariantsLength = ++variantsLength;
 }
```

This caps `_reportVariantsLength` — and every loop over the variants — at the committee size, no matter how many hashes a member submits. All existing semantics are preserved: resubmitting the identical hash still reverts (`DuplicateReport`); a different hash still moves the member's vote and triggers `discardConsensusReport` if it drops a reached consensus below quorum.

The staking modules (`lidofinance/staking-modules`) run a vendored copy of `HashConsensus` with the same `_reportVariants` storage and are independently exposed to this DoS; the same fix is applied there (see Affected Contracts in Part 1).

### Deployment Summary

**Redeployed at a new address (standalone, non-upgradeable) — references must be repointed by governance:**

| Contract                                                      | Repointing required                                                                         |
|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| `HashConsensus` for `AccountingOracle` (core)                 | `AccountingOracle.setConsensusContract`.                                                    |
| `HashConsensus` for `ValidatorsExitBusOracle` (core)          | `ValidatorsExitBusOracle.setConsensusContract`.                                             |
| `HashConsensus` for CSM's `FeeOracle` (staking modules)       | `CSFeeOracle.setConsensusContract`.                                                         |
| `HashConsensus` for each further staking-module `FeeOracle`   | That module's `FeeOracle.setConsensusContract`.                                             |
| `OracleReportSanityChecker`                                   | Only if the second-opinion-oracle path is adopted; update the `LidoLocator` reference.      |

**Implementation redeployed behind the existing proxy (address preserved):**

| Contract                                    | Notes                                                                                                              |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `AccountingOracle`                          | New implementation; proxy upgraded, address unchanged. Carries the `AccountingOracle` semantic-conversion changes. |
| `ValidatorsExitBusOracle`                   | New implementation; proxy upgraded, address unchanged.                                                             |
| Staking-module `FeeOracle`s (CSM: `CSFeeOracle`) | New implementation; proxy upgraded, address unchanged.                                                       |
| `VaultHub`, `LazyOracle`                    | New implementation; proxy upgraded, address unchanged.                                                             |

**Library redeployed and re-linked:**

| Contract                 | Notes                                                                                                                                                                              |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `RefSlotCache` (library) | Redeployed and re-linked into `VaultHub` / `LazyOracle` as part of their upgrade. The cached value is an opaque `uint48` key with no slot arithmetic; it simply holds a timestamp. |

Every oracle has its own `HashConsensus`, so this release redeploys **at least four** instances: two in core (`AccountingOracle`, `ValidatorsExitBusOracle`) and one per staking-module fee oracle (CSM, plus CSM 0x02 if it is deployed by then). `HashConsensus` is the contract whose **address changes**. Any off-chain service, dashboard, or governance config that hardcodes a `HashConsensus` address must be updated alongside the `setConsensusContract` calls.

## Security Considerations

### HashConsensus DoS fix

The bounded storage model eliminates the spam vector: no matter how many distinct hashes a member submits in a frame, only that member's latest hash holds non-zero support, and abandoned variant slots are reused. The variants array, and the cost of `submitReport` and `_isQuorumReached`, are therefore bounded by the committee size rather than by the number of submissions.

Members can still change their submitted hash, as before. This leaves a quorum-formation risk in adversarial conditions: a member oscillating between two hashes could delay a stable majority. With the current 5-of-9 quorum, a single oscillating member cannot prevent quorum if the honest members agree.

### Timestamp-based frames

The migration-point boundary is derived on-chain from the legacy contract (see Migration Path), so there is no gap or overlap between the last slot-based frame and the first timestamp-based one. Stored slot-valued references are converted at the same time, so no time-delta math mixes slots and timestamps.

## Links

- EIP-7782 (Ethereum slot time reduction): https://eips.ethereum.org/EIPS/eip-7782
- EIP-8198 (Quick Slots — runtime-configurable slot duration): https://eips.ethereum.org/EIPS/eip-8198
- Core repository (`lidofinance/core`): https://github.com/lidofinance/core
- Staking modules repository — forked oracle stack (`lidofinance/staking-modules`): https://github.com/lidofinance/staking-modules
- HashConsensus DoS vulnerability issue (`lidofinance/core#1379`): https://github.com/lidofinance/core/issues/1379
- Affected methods — full inventory of methods called on the changed contracts: https://hackmd.io/@wvZO20ANTOmvV4DSaQp8hQ/B1tPDuxffx

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
