---
lip: 38
title: "Withdrawals Oracle and Active Rebalancing"
status: WIP
author: Raman Siamionau (@F4ever), Dmitry Gusakov (@dgusakov), Maksim Kuraian (@mkurayan)
discussions-to: <Create a new thread on https://research.lido.fi/ and drop the link here>
created: 2026-06-26
updated: 2026-12-21
---

## Simple Summary

This proposal changes how the Lido protocol pulls stake back from validators. Instead of relying on Node Operators to pre-sign exit messages and run software to broadcast them, the protocol requests withdrawals directly from the withdrawal credentials contract using [EIP-7002](https://eips.ethereum.org/EIPS/eip-7002). Partial withdrawals are supported so that, in most cases, validators' balance can be reduced without a need for a full exit. Node Operators no longer need to maintain exit messages or run ejector software. Two now-unnecessary mechanisms are also removed: exit delay verification with late-exit penalties, and exit requests hash delivery via EasyTrack.

This proposal also introduces **Active Rebalancing**: a controlled, rate-limited way to move stake away from Curated Module v2 operators above their target share, instead of waiting for deposits and withdrawals to even it out.

## Abstract

We propose to rework the Validators Exit Bus Oracle (VEBO), on-chain and off-chain, so that it stops requesting exits through pre-signed exit messages and instead issues EIP-7002 withdrawal requests: partial withdrawal requests (PWRs) and full withdrawal requests (FWRs). To reflect its new role, the contract is renamed to the **Withdrawals Oracle (WO)**.

**On-chain**, we add a new **`TriggerableWithdrawalsBus` contract** that stores a **FIFO queue** of withdrawal request intents (partial and full), appended by the WO on each Oracle report. Anyone can call a public function on the queue to process requests in order and send them through the `TriggerableWithdrawalsGateway` (TWG) to the EIP-7002 predeploy. The proposal also removes two mechanisms of the Triggerable Withdrawals framework ([LIP-30](./lip-30.md)) that the new flow makes redundant: exit delay verification with late-exit penalties, and exit requests hash delivery via EasyTrack.

**Off-chain**, we rework the exit-ordering logic so it selects both which validators to exit and the withdrawal amount per validator. This adds support for **partial withdrawal requests** — preferring PWRs against `0x02` validators and falling back to FWRs where PWRs are not applicable — and for **Active Rebalancing**: additional, rate-limited exits against CMv2 operators whose `currentStake` exceeds their `targetStake`, moving the module toward its target distribution.

## Motivation

### Limitations of the current VEBO

The current VEBO depends on Node Operators uploading pre-signed validator exit messages and on the Validator Ejector software to broadcast them. This mechanism has worked reliably since it went live with Lido V2, but the design has structural limits:

- **Full exits only.** The flow exclusively supports full validator exits.
- **Limited upload capacity.** Only a limited number of pre-signed exit messages can be uploaded for each Node Operator. This limits the harm if an operator's signing system is compromised, but also limits how many and which validators the Validator Ejector can exit.
- **Operational overhead.** Every Node Operator must run and secure dedicated Validator Ejector software, and the protocol must verify that they do.
- **Limited exit selection.** Because VEBO can request only specific pre-signed keys, it is hard to optimize the exit order, reduce sweep delay, or target an exact amount of stake.

### Why withdrawal-based exits

EIP-7002 lets the protocol trigger withdrawals from the execution layer using validators' `0x01` and `0x02` withdrawal credentials. Building the WO around PWRs and FWRs:

- Allows **precise stake exit** from `0x02` validators in CMv2 using partial withdrawals, leaving the validator active.
- **Eliminates unproductive stake time** — ETH keeps earning rewards right up until a withdrawal is processed, with no idle time behind a queued full exit waiting for the sweep to reach the exited validator.
- **Removes the need** for operators to maintain pre-signed exit messages and run dedicated Validator Ejector software.
- Enables simple **full exits** via EIP-7002, without unpacking exit data from a VEBO report.

### Why active rebalancing

Today, stake redistribution across Node Operators and modules happens mostly through organic inflows (new deposits) and outflows (withdrawal demand). The two existing levers beyond this flow serve other purposes: the **boosted exit mode** of the operator target limit ([LIP-25](./lip-25.md)) is a measure for offboarding an operator, and the **deposit reserve** ([LIP-35](./lip-35.md)) is a static mechanism for guaranteeing a stable flow of deposits to a dedicated module, as with the CMv2 onboarding. Neither can pull an over-target CMv2 operator back toward its target stake on a controlled schedule. For CMv2 we need a mechanism that can deliberately move the module toward its target distribution while staying compatible with the regular withdrawal and deposit flow. The WO flow makes such a mechanism natural to express: rebalancing is simply additional, rate-limited exit demand against over-target operators.

## Specification

![withdrawal_intents](./assets/lip-38/withdrawal_intents.png)

### Overview

The diagram above shows the two paths by which withdrawal requests reach the EIP-7002 system contract. Both converge on the `TriggerableWithdrawalsGateway` (TWG) — the single entry point for every partial (PWR) or full (FWR) withdrawal request — and each caller (consumer) draws from its own pair of rate limits: a PWR limit in ETH and an FWR limit in validators; a batch that does not fit into the caller's remaining limits reverts as a whole. The TWG forwards each request with the exact EIP-7002 fee to the `WithdrawalVault`, which encodes it and submits it to the EIP-7002 system contract. The TWG refunds any unused fee to the caller-specified refund recipient.

With the transition to EIP-7002 usage for stake withdrawals, two mechanisms introduced by the [Triggerable Withdrawals](./lip-30.md) framework become redundant and are removed in this LIP: **exit delay verification with late-exit penalties** and **exit requests hash delivery via EasyTrack**. The off-chain Validator Ejector can be used only for WO-requested FWRs (see [Deprecating the Validator Ejector](#deprecating-the-validator-ejector)).

#### Oracle withdrawals flow

1. **The off-chain Oracle computes withdrawal request intents.** The Oracle daemon reads its parameters from `OracleDaemonConfig` and builds the ordered list of withdrawal request intents — each a PWR against a `0x02` validator or an FWR — in three sequential phases:
    - Phase 1 — cover regular **withdrawal-queue demand**;
    - Phase 2 — issue **forced validator exits**;
    - Phase 3 — add **active rebalancing** within CMv2. Phase 3 is optional and can be switched off (leaving only Phases 1–2).
2. **The off-chain Oracle submits the report to the WO contract.** On submission, the WO:
    - checks the report's total requested withdrawal balance in ETH against the [sanity checker limit](#oraclereportsanitychecker), weighing each PWR at its `amount` and each FWR at the max-EB weight for its module's WC type (see [OracleReportSanityChecker](#oraclereportsanitychecker));
    - retrieves the validators' public keys from the modules via the `StakingRouter` using their key indices and, for every PWR, checks that the target module has `partialWithdrawalsAllowed` set;
    - appends the intents, in report order, to the single FIFO queue in the `TriggerableWithdrawalsBus` contract;
    - emits a `WithdrawalRequested` event per intent.
3. **Execute queued intents from `TriggerableWithdrawalsBus`.** An executor (the [Triggerable Withdrawals Bus Bot](#triggerable-withdrawals-bus-bot) or any other caller) calls the permissionless `processWithdrawalIntents`, passing the exact number of intents to process and the required EIP-7002 fee. The queue pops exactly that many intents from its head (the call reverts if the queue holds fewer), in order, and hands them with the fee to the TWG, which turns them into actual withdrawal requests. If the batch exceeds the remaining PWR or FWR limit of the WO consumer on the TWG, the whole call reverts and the intents stay at the head of the queue, so the executor must size the batch to fit both remaining limits.

### Rationale

#### Single FIFO queue

![single_queue](./assets/lip-38/single_queue.png)

Withdrawal request intents (both PWRs and FWRs) are stored in a single FIFO queue and processed in submission order, each becoming an actual EIP-7002 withdrawal request only once executed. We chose this model because:

- **Simplicity.** One queue is simple to process on-chain and does not need separate concurrency controls.
- **Safety with public execution.** The strict execution order of withdrawal intents within the queue limits interference by public callers and removes the possibility of [FWR-replay DDoS](./lip-30.md#62-spam-attack-on-tw-limits-trying-to-censorship-usefull-twr).

The trade-offs are:

- **No skipping.** Requests must run in order. A request that is no longer valid must still run before the queue can move forward. We do not add a skip function because it would add on-chain complexity. This assumption holds only while EIP-7002 fees are low. As an emergency measure, the DAO can drop the whole queue by vote (see [Clearing the queue](#clearing-the-queue)).
- **No choice at execution time.** Because the order is fixed, the executor cannot optimize it later, for example to reduce FWR sweep delay. This is acceptable because CMv2 should mostly use PWRs. CSM instances (`0x01` and `0x02`) do not support PWRs because of their FIFO stake-distribution mechanism and the need for a key to remain fully bonded.
- **PWR/FWR concurrency.** PWRs and FWRs share the same EIP-7002 throughput. The WO manages this through ordering and batching. They can also conflict for one validator: a pending PWR blocks a later FWR, and the later request is rejected by the CL and must be sent again (see [Shared iterator mechanics](#shared-iterator-mechanics) and [Security Considerations](#security-considerations)).

#### Deprecating the Validator Ejector

The Validator Ejector cannot process PWRs, and the new system expects few FWRs. Historical mainnet data shows that EIP-7002 fee spikes are short and end before the WO can react. With fewer validators and no planned reduction in EIP-7002 throughput, request fees should remain reasonable. The Validator Ejector can therefore be used for **FWRs only**: it may pick up FWR intents from `WithdrawalRequested` events (`amountGwei == 0`) and broadcast the operator's pre-signed exit message. PWRs are always executed through the `TriggerableWithdrawalsBus`.

#### Removing exit delay verification and late-exit penalties

Late-exit penalties exist because the exit is performed by the Node Operator, whose Validator Ejector broadcasts a pre-signed exit message, and the protocol cannot know whether that happened without a CL state proof. With the proposed changes the protocol submits the withdrawal request through EIP-7002 and the consensus layer executes it with no action from the operator. Nothing can fail or be ignored on the operator side, so there is nothing to prove and no reason for a penalty.

#### Removing exit requests hash delivery via EasyTrack

The [`SubmitExitRequestHashes` EasyTrack factories](./lip-30.md#appendix-b---easy-track-factories-for-veb) let Curated and sDVT Node Operators submit exit requests through VEBO's `submitExitRequestsHash` without Oracle quorum. They are primarily a safety net for operators who lose access to validator signing keys and therefore cannot sign a voluntary exit. This need disappears: **CMv1** is being consolidated into CMv2, and **sDVT** runs distributed validators, where losing the keys is unlikely, and is going to be deprecated in the near future as well.

**CSM and CMv2** trigger exits directly through the TWG and do not rely on this flow (see [TriggerableWithdrawalsGateway](#triggerablewithdrawalsgateway-twg)).

With no consumer left, the hash-delivery entry points and the EasyTrack factories built on them can be safely removed.

#### Per-consumer PWR and FWR limits

We are updating the `TriggerableWithdrawalsGateway`. Its single global count-based limit is replaced with **per-consumer limits**: every caller — the WO path (via the `TriggerableWithdrawalsBus`) and each staking module's `Ejector` (CSM, CSM `0x02`, CMv2) — has its own quota, so one consumer cannot exhaust the budget of another. Each consumer's quota has **two independent parts**:

- **PWR limit, in ETH.** A PWR withdraws exactly `amountGwei`, so the stake it moves is known on-chain and the limit can bound it precisely.
- **FWR limit, in validators.** The stake an FWR moves is the validator's balance, which the TWG cannot see — it ranges from ~32 ETH (`0x01`) to 2048 ETH (`0x02`). Counting FWRs in validators avoids weighing every FWR at a worst-case 2048 ETH, which would overstate a `0x01` exit ~64× and let a few FWRs drain the budget for PWRs.

### Off-chain Oracle: ordering and rebalancing logic

Per report, the Oracle produces the ordered list of withdrawal request intents. It runs the exit-order iterator ([`exit_order_iterator.py`](https://github.com/lidofinance/lido-oracle/blob/f352b8552b717ebf8ecaf3bd0f5cf6785909ec17/src/services/exit_order_iterator.py#L106)) — generalized from "pick the next validators to fully exit" to "pick the next validators and the amount (PWR/FWR) to withdraw" — across **three sequential phases**, each with its own demand source.

#### Shared iterator mechanics

All three phases reuse the same machinery. It is driven by one governance-tunable parameter, stored in the `OracleDaemonConfig` smart contract so it can be changed without an Oracle release:

- **`EXIT_ITERATION_CHUNK`** (default **32 ETH**) — the fixed unit of demand the iterator allocates per step.

**Iteration granularity.** The iterator processes exit demand in fixed `EXIT_ITERATION_CHUNK` (32 ETH) steps. Each step gives one chunk of demand to the highest-ranked operator and one of its validators, then ranks again. This keeps the order balanced across operators. The default chunk matches the 32 ETH unit in which the `StakingRouter` allocates deposits across modules, so the iterator does not withdraw stake more finely than a module receives it, and deviations smaller than one chunk are left alone instead of costing a request fee each time. A chunk becomes a PWR of up to `EXIT_ITERATION_CHUNK` from a `0x02` validator, or an FWR.

**PWR vs. FWR selection.** The Oracle always prefers a PWR. A validator is **PWR-eligible** when its module has `partialWithdrawalsAllowed` set in the `StakingRouter` and its balance is **at least 33 ETH**, i.e. at least 1 ETH above `MIN_ACTIVATION_BALANCE` (32 ETH). If the highest-ranked Node Operator has a PWR-eligible validator, the step takes a partial withdrawal of `floor(min(EXIT_ITERATION_CHUNK, balance − MIN_ACTIVATION_BALANCE))` from it, leaving the validator active. Eligibility and the step amount use the validator's remaining balance (see [In-flight withdrawals](#in-flight-withdrawals)), so every step takes at least 1 ETH and the combined PWR never exceeds the validator's excess balance. Only if the operator has **no** PWR-eligible validator does the Oracle issue an **FWR** for its oldest validator with no in-flight PWR — the one with the lowest validator index among them (see [No FWR over an unprocessed PWR](#shared-iterator-mechanics)). Validators with an in-flight PWR are skipped; if all of the operator's validators have one, no FWR is issued for it in this step. More than one step can select the same validator in one report. These allocations are combined into one PWR intent, so the final PWR can be larger than `EXIT_ITERATION_CHUNK`. The Oracle stops allocating to a validator once its PWR reaches `MAX_PWR_AMOUNT`, since a `0x02` validator can hold more than 2048 ETH until the sweep skims the excess. Each WO report MUST contain at most one PWR intent per validator, and its amount MUST pass the WO's PWR checks: a multiple of 1 ETH, from `MIN_PWR_AMOUNT` (1 ETH) to `MAX_PWR_AMOUNT` (2016 ETH) (see [WithdrawalsOracle](#withdrawalsoracle)).

**Forced exits are FWR-only.** Force-exit limits are counted in validators (`currentValidators − targetValidators`). Every request the iterator issues for an operator over its force-exit limit MUST therefore be an FWR, and the PWR preference above does not apply to it. The iterator walks the operator's validators in ascending validator index and takes the first one with no in-flight PWR (see [No FWR over an unprocessed PWR](#shared-iterator-mechanics)); validators with an in-flight PWR are skipped. A skipped validator gets **no request** in this report, in any phase: no FWR, and no new PWR either. Its exit waits until its in-flight PWRs clear, and an FWR can be issued for it in a later report. The operator's other validators with no in-flight PWR can still receive FWRs in this report. Only the part of the forced exit that they cannot cover waits for a later report.

**No FWR over an unprocessed PWR.** The Oracle MUST NOT issue an FWR for a validator that has an in-flight PWR at any of these stages:

- queued in the **`TriggerableWithdrawalsBus`** FIFO queue (read via `getWithdrawalIntents`);
- queued in the **EIP-7002 system contract**, not yet dequeued to the CL (read from the contract's request queue storage);
- pending on the **CL**, in `state.pending_partial_withdrawals`.

It can use an FWR only in a later report, once no PWR for that validator is left at any of these stages. See [Security Considerations](#security-considerations).

A PWR added earlier in **this report** does not block an FWR. If a validator with no in-flight PWR is selected for an FWR after it already got PWR allocations in this report, the Oracle replaces its PWR intent with a single FWR intent, so the report never contains both a PWR and an FWR for the same validator.

**No request over an in-flight FWR.** The Oracle MUST NOT select, in any phase, a validator that has an in-flight FWR — queued in the `TriggerableWithdrawalsBus` FIFO queue or in the EIP-7002 system contract.

**Exit-eligibility floor for freshly activated validators.** The CL silently drops any EIP-7002 withdrawal request — PWR or FWR — for a validator that has not yet been active for `SHARD_COMMITTEE_PERIOD` (256 epochs, ~27.3 hours) since its `activation_epoch`. The iterator MUST NOT select such a validator for withdrawal in any phase. This affects selection only: a validator still inside its `SHARD_COMMITTEE_PERIOD` window continues to count normally toward all stake and weight accounting.

**Per-report exit limit.** The iterator stops adding requests when the report's total exit balance (`max_current_exit_balance`) reaches the per-report [sanity checker limit](#oraclereportsanitychecker). All three phases share this limit. Requests are weighed with the **same formula as the on-chain sanity check** — `amount` for a PWR, and max-EB weight for the module's WC type for an FWR. Independently, the iterator stops once the report holds 200 records (see [WithdrawalsOracle](#withdrawalsoracle)).

#### Income prediction

Phase 1 needs to know how much of the WQ demand will be covered without new requests. The Oracle predicts the ETH that will reach the EL up to a horizon `T` and requests withdrawals only for the remainder:

```
available(T) = elBalance                // EL rewards vault + WithdrawalVault + withdrawals reserve
             + liquidRewards(T)         // rewards that actually reach the EL by T
             + inFlight(T)              // already-requested withdrawals that land by T
             − depositLock(T)           // ETH expected to be consumed by new deposits

Phase 1 adds requests until  requested + available(T) ≥ unfinalizedStETH
```

`depositLock(T)` is the ETH that new deposits are expected to take from the [deposit reserve](./lip-35.md#deposit-reserve) before `T`:

```
depositLock(T) = fullFrames(T) × min(depositsReserveTarget, MAX_STETH_WITHDRAWAL_AMOUNT) / 2
```

`fullFrames(T)` is the number of complete **AccountingOracle** frames (1 day each) between the report's `refSlot` and `T`. It counts AO frames, so the WO report frequency does not affect `depositLock(T)`.

`requested` counts each request at the ETH it brings in: `amount` for a PWR, and the validator's current **balance** for an FWR. If a validator has an FWR — in this report or in flight — its PWRs count **0**: the PWRs and the FWR together cannot bring in more than the validator's balance, and the FWR already counts all of it.

##### Liquid rewards

Only rewards that reach the EL by `T` (see [Prediction horizon](#prediction-horizon)) count. The historical rate is split into two components, both derived over `PREDICTION_DURATION_IN_SLOTS`:

- **EL rewards** — priority fees and MEV are paid to the EL rewards vault regardless of WC type, so they are always liquid. The rate is taken from `executionLayerRewardsWithdrawn` alone.
- **CL rewards** — normalized per unit of effective balance: `clRatePerEB = Σ(postCLBalance + withdrawalsWithdrawn − preCLBalance) / (timeElapsed × lidoEffectiveBalance)`. They count only for validators the CL sweep skims:
    - `0x01` validators — all CL rewards are skimmed;
    - `0x02` validators at the cap (`effective_balance == 2048 ETH`) — all CL rewards are skimmed;
    - `0x02` validators below the cap — CL rewards compound on the validator and contribute nothing.

```
liquidRewards(T) = elRate × T
                 + Σ_skimmed clRatePerEB × effective_balance × T
```

This extrapolation of historical reward rates and effective balances at `refSlot` over the full horizon `T` is an accepted approximation. It does not model the timing of individual validator exits or changes in earning stake and liquid-reward eligibility, including after PWRs. It may therefore overestimate liquid rewards if stake exits before the end of `T`.

##### In-flight withdrawals

Withdrawals already requested in earlier reports MUST be counted. They come from four sources:

- **CL pending partial withdrawals** — Lido entries in `state.pending_partial_withdrawals`. They arrive after their `withdrawable_epoch`.
- **Unprocessed EIP-7002 requests** — Lido requests (`source_address` is the `WithdrawalVault`) still queued in the EIP-7002 system contract, not yet dequeued to the CL; read from the contract's request queue storage at the report's reference block. The CL dequeues them ahead of the `TriggerableWithdrawalsBus` intents, so their exit epoch is projected through the exit churn first, starting after the CL's current `earliest_exit_epoch`.
- **Unprocessed `TriggerableWithdrawalsBus` intents** — read via `getWithdrawalIntents`. Their exit epoch is projected through the exit churn, as for new requests, after the unprocessed EIP-7002 requests.
- **Lido validators with an exit already initiated on the CL** (`exit_epoch` set) — whether by a Lido request or a voluntary exit by the operator; slashed validators are not counted (see rule 2 below). They arrive after their `withdrawable_epoch`.

One validator can appear in more than one source, for example a queued FWR or PWR for a validator that was then slashed or exited voluntarily. `inFlight(T)` is therefore computed **per validator**, counting each validator **once**, by the first rule that matches:

1. **Consolidation source** (`source_index` of an entry in `state.pending_consolidations`) — counts **0**. Its balance moves to the target validator, not to the `WithdrawalVault`. This matches the current Oracle, which excludes consolidation sources from withdrawable balance.
2. **Slashed** — counts **0** and never extends `T`. Its `withdrawable_epoch` is set at least `EPOCHS_PER_SLASHINGS_VECTOR` (8,192 epochs, ~36 days) after slashing, usually far beyond `T`, and its final balance depends on the not-yet-applied correlation penalty. Ignoring it only understates incoming ETH, so the Oracle errs toward requesting slightly more.
3. **Exit initiated, not slashed** (`exit_epoch` set) — **always** counts, at its **balance**. Its pending partials and queued intents add nothing: after `exit_epoch` is set, the CL ignores new withdrawal requests for the validator and processes its pending partials as 0.
4. **Queued FWR** (in the EIP-7002 system contract or the `TriggerableWithdrawalsBus`) with no entry in `state.pending_partial_withdrawals` — counts at its **balance**.
5. **Otherwise** — the sum of its PWRs at every stage: pending on the CL (`state.pending_partial_withdrawals`), queued in the EIP-7002 system contract, and queued in the `TriggerableWithdrawalsBus`; capped at `balance − MIN_ACTIVATION_BALANCE`, as the CL applies them one by one against the remaining balance. A queued FWR for such a validator adds nothing.

Validators under rules 3–5 always contribute, and their withdrawable epoch (actual, or projected for queued intents) extends `T` (see [Prediction horizon](#prediction-horizon)). These rules prevent double counting of overlapping requests and estimate `inFlight(T)` using validator balances at `refSlot`.

In-flight PWRs and PWR allocations made earlier in **this report** both reduce the validator's balance for selection: PWR eligibility (balance ≥ 33 ETH) and the step amount are evaluated on `balance − in-flight PWRs − this report's earlier allocations` of that validator.

##### Prediction horizon

Each request is assigned an expected arrival epoch on the EL. PWRs and FWRs consume the same CL exit churn (`compute_exit_epoch_and_update_churn`), so the churn is simulated over in-flight requests first and then over the requests of this report, in FIFO order. Both request types use the same formula:

```
arrival = exit_epoch + MIN_VALIDATOR_WITHDRAWABILITY_DELAY
```

The sweep delay (FWR) and the pending-partials drain delay (PWR) are intentionally ignored. Both only push arrival later, so ignoring them shortens `T` and, by itself, lowers the predicted rewards. The overall prediction remains an approximation and does not guarantee that the requested withdrawals will fully cover demand.

The horizon `T` is the latest arrival epoch among the in-flight requests and the requests added to this report so far, excluding slashed validators (see [In-flight withdrawals](#in-flight-withdrawals)).

#### Phase 1 — Cover withdrawal-queue demand

Phase 1 covers the current **withdrawal-queue (WQ) demand**, preferring PWRs over full exits where possible. It stops once the ETH requested in this report plus the predicted available ETH covers the unfinalized stETH in the WQ (see [Income prediction](#income-prediction)). It walks that demand in `EXIT_ITERATION_CHUNK` steps, ranking validators at each step by, in order:

1. **Forced-exit deviation** — operators over a force-exit limit first, by how far `currentValidators − targetValidators` exceeds the threshold. While an operator is over its force-exit limit, its selected validators are always exited with an **FWR**, skipping predicates 5–6 (see [Forced exits are FWR-only](#shared-iterator-mechanics)).
2. **Soft-exit deviation** — same idea for soft-exit limits, after forced exits.
3. **Module exit-share deviation** — modules above their `priorityExitShareThreshold` (set in the `StakingRouter`, relative to total protocol balance) get elevated priority.
4. **Target-stake deviation** — operators furthest **above** their target stake exit first, where `targetStake = moduleStake × operatorWeight / moduleTotalWeight`. Operator weights come from [LIP-35](./lip-35.md): read on-chain via `getOperatorWeights` for CMv2, aggregated via the Meta Registry for CMv1, and a uniform baseline weight elsewhere. For non-CMv2 modules, this criterion uses the module's and operator's own stake, with `externalStake = 0`.
5. **Already-requested validators** — validators that already have PWR demand allocated to them **within this report** rank first, but only while their remaining balance stays PWR-eligible (at least 33 ETH). This concentrates exited balance into as few validators as possible, taking more balance from one validator before moving to the next.
6. **Smallest PWR-eligible validator** — among the operator's PWR-eligible validators, prefer the one with the **smallest balance that is greater than or equal to 33 ETH** and take a PWR from it. This leaves the validator active. Since top-ups fill the oldest validators first, this drains the partially filled validator first and keeps fully topped-up validators at the cap, where their rewards keep being skimmed. Ties are broken by the lowest validator index.
7. **Oldest validator (FWR)** — only if the operator has no PWR-eligible validator: the validator with the lowest validator index among those with no in-flight PWR, exited with an FWR.

#### Phase 2 — Forced validator exits

After WQ demand is covered, the iterator satisfies any not-yet-fulfilled **forced-exit obligations**. Every Phase 2 request is an **FWR** (see [Forced exits are FWR-only](#shared-iterator-mechanics)).

1. **Forced-exit deviation** — operators over a force-exit limit first, by how far `currentValidators − targetValidators` exceeds the threshold.
2. **Lowest validator index** — within an operator, ascending validator index, skipping validators with an in-flight PWR.

#### Phase 3 — Active rebalancing

This phase applies **only to the CMv2 staking module** and adds exit demand against operators drifting above their target stake, pushing the module back toward its target distribution.

**Data model.** Phase 3 and Phase 1 criterion 4 for CMv2 use the following definitions:

Rebalancing works **per CMv2 node operator id**. It uses the same weights and the same split of the `OperatorGroup`'s external (CMv1) stake as the CMv2 deposit allocator ([LIP-33 Meta Registry](./lip-33.md#meta-operators-registry)), but measures stake from the CL state at `refSlot`. The allocator counts external stake as 32 ETH per active CMv1 validator and CMv2 stake by the balances tracked in the module ([LIP-42](./lip-42.md#new-balance-tracking-mechanism-for-cmv2)), so the two can differ for a short time, for example while a CMv1 exit is in flight.

- **`operatorWeight`** — the operator's **effective** weight `ew_i = w_i × share_i / 10,000`, as returned by `getOperatorWeights` ([LIP-35](./lip-35.md)).
- **`moduleTotalWeight`** — the sum of `operatorWeight` over operators participating in the calculation, **excluding** operators inside the grace period (see the grace period below).
- **`externalStake`** — the operator's share of its group's external stake, `es_i = totalExternalStake × ew_i / Σ ew_group`. `0` for an operator whose group has no external operators.
- **`totalExternalStake`** — the active CMv1 balance of the group's `ExternalOperator` records ([LIP-33](./lip-33.md#accounting-for-the-external-stake)) **minus their in-flight withdrawals**, counted per validator by the [In-flight withdrawals](#in-flight-withdrawals) rules **without the horizon `T`**, including requests added earlier in this report.
- **`currentStake`** = active CMv2 balance − in-flight withdrawals + incoming deposits + `externalStake`, where:
  - **in-flight withdrawals** are counted per validator by the [In-flight withdrawals](#in-flight-withdrawals) rules **without the horizon `T`**, including requests added earlier in this report, and only for validators included in the active balance;
  - **incoming deposits** are the operator's deposits and top-ups in CL `pending_deposits` at `refSlot`.
- **`moduleStake`** — the sum of `currentStake` over participating operators, **excluding** operators inside the grace period.
- **`moduleInTransit`** — the part of the protocol's ETH in transit that is expected to be deposited into CMv2 (see [ETH-in-transit budget](#eth-in-transit-budget)). Used **only in Phase 3**, and computed once at its start.
- **`targetStake`** = `(moduleStake + moduleInTransit) × operatorWeight / moduleTotalWeight` in Phase 3. Phase 1 criterion 4 uses `moduleStake × operatorWeight / moduleTotalWeight`, without `moduleInTransit`.
- **Exit source.** External stake counts toward `currentStake`, but rebalancing exits only the operator's **CMv2** validators. If an operator's excess over `targetStake` is larger than its CMv2 stake, rebalancing can exit at most its CMv2 stake, and the rest of the excess stays.
- **Request types.** All CMv2 validators use `0x02` credentials; rebalancing prefers PWRs but **issues an FWR** for an operator that has no PWR-eligible validator (see [PWR vs. FWR selection](#shared-iterator-mechanics)).

| `OracleDaemonConfig` key                 | Type          | Meaning                                                                                                                                                   |
|------------------------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ACTIVE_REBALANCING_ENABLED`             | bool          | Global on/off for Phase 3.                                                                                                                                |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | Max stake that may exit for rebalancing in one WO report.                                                                                                 |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | Operator-level trigger: `currentStake` over `targetStake` as a share of `targetStake`.                                                                    |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | Module-level trigger: the sum of over-target stake across all operators as a share of total module stake.                                                 |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | Epochs since the operator's first validator `activation_epoch` before it counts toward `moduleStake`/`moduleTotalWeight` and participates in rebalancing. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | Max ETH in transit across the protocol up to which Phase 3 may add withdrawals (see [ETH-in-transit budget](#eth-in-transit-budget)).                     |

All six keys are editable by the CM Committee ([CMC](lip-33.md#cmc)) directly through a dedicated contract, the `ActiveRebalancingConfigManager` (see [Active rebalancing config manager](#active-rebalancing-config-manager)).

**Trigger.** Phase 3 requires `ACTIVE_REBALANCING_ENABLED` to be set and a positive [ETH-in-transit budget](#eth-in-transit-budget), and runs when **one or more** of the following conditions holds:

1. **Operator-level** — at least one operator's `currentStake` exceeds `targetStake × (1 + ACTIVE_REBALANCING_OPERATOR_EXCESS_BP / 10,000)`;
2. **Module-level** — the sum of stake above target stake across all operators within the module exceeds a defined percentage of the total module stake.
   `Σ max(0, currentStake − targetStake) > moduleStake × ACTIVE_REBALANCING_MODULE_EXCESS_BP / 10,000`
   (summed over operators outside the grace period).

While neither condition holds, Phase 3 stays dormant, so small temporary differences do not create exit churn.

##### ETH-in-transit budget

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

- **`inFlightAll`** counts every withdrawal requested earlier and not yet withdrawn, from all four sources and by the per-validator rules of [In-flight withdrawals](#in-flight-withdrawals), but **without the horizon `T`**: a request counts however late it is expected to arrive. It also includes the requests added by Phases 1 and 2 of this report.
- **When computed.** `ethInTransit`, `moduleInTransit` and `rebalancingBudget` are computed once, at the start of Phase 3, after Phases 1 and 2 have added their requests, at the same moment the targets are fixed (see the stopping condition below). Phases 1 and 2 do not use them.
- **Module split.** The Oracle splits `ethInTransit` across modules with the `StakingRouter` view `getDepositAllocations`, called at the reference block, once with `false` and once with `true`, and takes the larger CMv2 entry as `moduleInTransit`.
- **Deposits reserve first.** Lido fills the [deposits reserve](./lip-35.md#deposit-reserve) before it covers the WQ, so the depositable buffer always goes to the modules. Of the ETH still to arrive, only the part above the WQ demand the buffer does not cover yet returns to the modules; ETH that finalizes the WQ does not. The Oracle does not model the reserve being refilled on later AccountingOracle reports, so `moduleInTransit` can be lower than what CMv2 actually receives. Since `ethInTransit` is at least the depositable buffer, `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT` must be set above the deposits reserve target, or Phase 3 never runs.
- **Stuck buffer.** `ethInTransit` also counts new stake waiting in the buffer. If the buffer cannot be deposited, for example because the modules have no free keys, the budget shrinks and Phase 3 can stop. This is intended: more withdrawals would only add to the stuck buffer.
- **Pending deposits** are already counted in `currentStake`, so each withdrawn ETH is counted exactly once on its way back: in `moduleInTransit` until it is deposited, then in `currentStake`.
- **Grace period.** `moduleInTransit` is counted in full, even though part of it may be deposited to operators inside the grace period. This can only raise the targets of participating operators, so it never adds withdrawals.

Phase 3 runs only if `rebalancingBudget` is positive. A step whose weight (see [Bounds](#phase-3--active-rebalancing)) exceeds the remaining `rebalancingBudget` is not added, and Phase 3 stops. Phase 3 therefore adds at most `rebalancingBudget`, and rebalancing never pushes ETH in transit above `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`. `moduleInTransit` prevents repeated withdrawals while the ETH is deposited as predicted.

**Stopping condition.** The trigger conditions are evaluated once, at the start of Phase 3. If either holds, the iterator fixes `targetStake` of every participating operator at that moment and adds rebalancing requests until one of the following happens:

1. the next step's weight exceeds the remaining `rebalancingBudget` (see [ETH-in-transit budget](#eth-in-transit-budget)), in which case that step is not added, or the shared per-report exit limit is reached;
2. every operator that was above its fixed `targetStake` at the start of Phase 3 has an excess over it below one `EXIT_ITERATION_CHUNK`, accounting for withdrawals already allocated in the current report.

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

**Bounds.** The total rebalancing stake added to the report is capped at `rebalancingBudget`, at most `ACTIVE_REBALANCING_RATE_LIMIT` (see [ETH-in-transit budget](#eth-in-transit-budget)). It weighs a PWR at its `amount` and an FWR at the validator's balance capped at its maximum effective balance. Rebalancing requests also count toward the remaining shared [per-report exit limit](#shared-iterator-mechanics). Rebalancing reduces excess stake; it does not guarantee that the withdrawn ETH is redeposited or that it reaches a specific under-target operator. That depends on future withdrawal demand, available buffer ETH, and the normal deposit-allocation rules.

**Weight changes.** CMv2 operator weights can change at any time, for example, due to ValMart weight boosts or strikes ([LIP-42](./lip-42.md)). Phase 3 uses the current weights, so a weight change can trigger rebalancing withdrawals from operators that became over-target. This is intended and bounded by the [ETH-in-transit budget](#eth-in-transit-budget).

**Ordering.** When it runs, the iterator ranks over-target CMv2 operators by, in order:

1. **Target-stake deviation** — node operators rank by the deviation `currentStake − targetStake`; the operator furthest **above** target ranks first.
2. **Already-requested validators** — validators with PWR demand already allocated **within this report** rank first, concentrating exited balance into as few validators as possible.
3. **Smallest PWR-eligible validator** — prefer the validator with the smallest balance that is greater than or equal to 33 ETH and take a PWR from it, so the validator stays active. Ties are broken by the lowest validator index.
4. **Oldest validator (FWR)** — only if the operator has no PWR-eligible validator: the validator with the lowest validator index among those with no in-flight PWR, exited with an FWR.

### On-chain withdrawal intents

#### WithdrawalsOracle

The `ValidatorsExitBusOracle` (VEBO) contract is renamed to `WithdrawalsOracle` (WO). The upgrade reuses the existing VEBO proxy, so the WO keeps the VEBO address. Storage slots keyed by the old contract name are renamed, and the finalize step of the upgrade migrates their data to the new slots.

The off-chain oracle daemon calls `submitReportData` with a `ReportData` structure whose `data` is a blob of fixed-width records packed together. The WO supports a **single report format**, so the `dataFormat` selector is removed from `ReportData` along with the format constants:

```solidity
struct ReportData {
    uint256 consensusVersion;
    uint256 refSlot;
    uint256 requestsCount;
    bytes   data;               // packed records, see below
}
```

Each record carries the withdrawal **amount**:

```
/// MSB <---------------------------------------------------LSB
/// |  3 bytes   |   5 bytes    |   8 bytes  |    8 bytes     |
/// |  moduleId  |  nodeOpId    |  keyIndex  |  amount (gwei) |
```

`amount` (uint64, gwei) — **new**; `0` = full withdrawal (FWR), `> 0` = partial withdrawal (PWR).

On submission the WO decodes each record into a `WithdrawalIntent` struct — a withdrawal request intent, not yet a real withdrawal request on the CL — and appends it to the `TriggerableWithdrawalsBus` via the role-gated `addWithdrawalIntents` call.

**Key resolution.** A record does not carry the validator pubkey. The WO resolves it on-chain from the record's `(moduleId, nodeOpId, keyIndex)` by reading the module's `getSigningKeys(nodeOpId, keyIndex, 1)`. Since `getSigningKeys` also returns keys that were added but never deposited, the WO **MUST check that the key is deposited** before it queues the intent:

- NOR and SDVT return `(pubkeys, signatures, used)` from `getSigningKeys`, where `used` marks a deposited key, so the WO takes the flag from the same call;
- CSM, CSM 0x02 and CMv2 return only the pubkeys; the WO compares `keyIndex` with the module's `getNodeOperatorTotalDepositedKeys(nodeOpId)`;
- if the key is not deposited, the whole call reverts with `KeyNotDeposited(moduleAddress, nodeOpId, keyIndex)`, where `moduleAddress` is the address of the record's module.

See [Security Considerations](#security-considerations) for the attack it prevents.

On `submitReportData`, the WO **MUST validate that every record with `amount > 0` (a PWR)**:

- targets a module with `partialWithdrawalsAllowed` set in the `StakingRouter` (see [StakingRouter](#stakingrouter));
- has `amount ≥ MIN_PWR_AMOUNT`, a constant equal to **1 ETH**. Every request costs an EIP-7002 fee, a record and a queue slot, so the WO rejects dust PWRs that would bring in almost no ETH;
- has `amount` that is a multiple of **1 ETH** (`amount % 1e9 == 0`, as `amount` is in gwei), so PWR accounting in the per-report sanity limit stays exact;
- has `amount ≤ MAX_PWR_AMOUNT`, a constant equal to `MAX_EFFECTIVE_BALANCE − MIN_ACTIVATION_BALANCE` = 2048 − 32 = **2016 ETH**. No PWR needs more: the CL never takes a validator below `MIN_ACTIVATION_BALANCE`, and balance above `MAX_EFFECTIVE_BALANCE` is swept automatically. Together with the TWG's PWR [max limit floor](#triggerablewithdrawalsgateway-twg), this cap guarantees that every queued PWR fits into a fully restored PWR quota while PWRs are enabled for the consumer.

Otherwise, the whole call reverts.

**Records per report.** A report MUST contain at most **200** records (`requestsCount ≤ 200`); otherwise `submitReportData` reverts. This is lower than the previous cap of 500 because of gas limits: every record is now written to storage in the `TriggerableWithdrawalsBus` queue instead of only being emitted as an event, and a 500-record report would not fit safely into a block. To reduce that cost, the Bus reuses storage slots of already processed intents (see [TriggerableWithdrawalsBus](#triggerablewithdrawalsbus)). The smaller cap is offset by more frequent reports (see **Report frequency** below).

**Report frequency.** The WO reports **9 times a day**: the upgrade sets the WO `HashConsensus` frame to **25 epochs** (~2.67 hours) via `setFrameConfig`, down from 45 epochs (~4.8 hours, 5 reports a day). 25 epochs divides the 225-epoch day evenly, so WO reference slots fall at the same times every day and stay aligned with the AccountingOracle frame. More frequent, smaller reports let the Oracle react to withdrawal demand sooner and keep each `submitReportData` call within the gas budget. Daily record capacity goes from 2,500 (5 × 500) to 1,800 (9 × 200); the daily exit-balance budget stays at 57,600 ETH (see [OracleReportSanityChecker](#oraclereportsanitychecker)).

```solidity
interface IWithdrawalsOracle {
    /// Off-chain oracle daemon submits the ordered, packed report; each record is decoded into a
    /// WithdrawalIntent and appended to the TriggerableWithdrawalsBus FIFO.
    function submitReportData(ReportData calldata report, uint256 contractVersion) external;

    /// Emitted for every queued intent.
    event WithdrawalRequested(
        uint256 indexed moduleId,
        uint256 indexed nodeOperatorId,
        uint256 indexed keyIndex,
        bytes   pubkey,
        uint256 amountGwei
    );
}
```

`WithdrawalRequested` replaces the `ValidatorExitRequest` event.

**Removed entry points.** The WO no longer triggers withdrawals itself; every request goes through the `TriggerableWithdrawalsBus`. The following are removed:

- **`submitExitRequestsHash` / `submitExitRequestsData`** — the hash-delivery path (see [Rationale](#removing-exit-requests-hash-delivery-via-easytrack)).
- **`triggerExits`** — it sends delivered exit requests to the TWG via `triggerFullWithdrawals`, which this release removes (see [TWG](#triggerablewithdrawalsgateway-twg)). Queued intents are executed through `processWithdrawalIntents` instead.

**Legacy request tracking.** The WO no longer uses legacy request-status or delivery tracking. `getDeliveryTimestamp` is removed, and the legacy interface for reading historical request statuses is not retained.

**VEBO limits.** The VEBO has two limits of its own today. Both are enforced only by `submitExitRequestsData`, so both are **removed** together with the hash-delivery path:

- **Exit-balance rate limit** (`setExitRequestLimit` / `getExitRequestLimitFullInfo`, [LIP-35](./lip-35.md#exit-rate-limit)). The rate of WO-path withdrawals is bounded by the Bus's consumer limits on the [TWG](#triggerablewithdrawalsgateway-twg) instead.
- **`maxValidatorsPerReport`** (`setMaxValidatorsPerReport` / `getMaxValidatorsPerReport`).

`EXIT_REQUEST_LIMIT_MANAGER_ROLE`, which manages both, is removed as well, and the upgrade revokes it from its holders.

The per-report balance check against the `OracleReportSanityChecker` is kept under new names (see [OracleReportSanityChecker](#oraclereportsanitychecker)).

**Cutover.** The `SUBMIT_REPORT_HASH_ROLE` held by EasyTrack is revoked. Legacy report hashes with exit data not yet delivered at the moment of the upgrade are **abandoned** — the new format cannot deliver them, and no legacy delivery path is retained. The underlying exit demand re-emerges organically from validator balances and is re-covered by subsequent WO reports.

**Pausability.** The WO stays pausable like the VEBO: `PAUSE_ROLE` is granted to the `CircuitBreaker` ([LIP-34](./lip-34.md)) and the DG Reseal Manager, and the WO is registered in the `CircuitBreaker`. While the WO is paused, `submitReportData` reverts, so no new intents are queued. Intents already in the queue are not affected.

#### OracleReportSanityChecker

The per-report check from [LIP-35](./lip-35.md#sanity-checker) is kept: on `submitReportData`, the WO computes the report's total exit balance and calls `checkWithdrawalsOracleReport(totalExitBalanceEth)`, which reverts if it exceeds `maxBalanceWithdrawalRequestedPerReportInEth`.

The check and its limit are renamed to match the WO, with the check logic unchanged:

- `checkExitBusOracleReport` → `checkWithdrawalsOracleReport`;
- `maxBalanceExitRequestedPerReportInEth` → `maxBalanceWithdrawalRequestedPerReportInEth` in `LimitsList`, together with its setter and event;
- `MAX_BALANCE_EXIT_REQUESTED_PER_REPORT_IN_ETH_ROLE` → `MAX_BALANCE_WITHDRAWAL_REQUESTED_PER_REPORT_IN_ETH_ROLE`. Since the role identifier changes, the upgrade grants the new role to the holders of the old one and revokes the old role.

**Limit value.** The per-report limit is scaled to the new [report frequency](#withdrawalsoracle), so that a day of reports can request at most 256 ETH per epoch:

```
maxBalanceWithdrawalRequestedPerReportInEth = 256 ETH × 225 epochs per day / 9 reports per day = 6,400 ETH
```

The upgrade sets the limit to **6,400 ETH**.

What changes is how the WO weighs a report, because it can now carry PWRs:

- **PWR** — weighed at its `amount`. Every PWR `amount` is a whole number of ETH (see [WithdrawalsOracle](#withdrawalsoracle)), so the report's PWR sum converts to the ETH limit without rounding.
- **FWR** — weighed at the max-EB weight of its module's WC type: `getMaxEffectiveBalanceWeightWCType01()` for `0x01` modules and `getMaxEffectiveBalanceWeightWCType02()` for `0x02` modules. These weights are configurable on-chain via `MAX_EFFECTIVE_BALANCE_WEIGHTS_MANAGER_ROLE` and are currently 32 ETH and 2048 ETH. The WO reads them at submission; it does not hard-code them.

The off-chain Oracle MUST read the same weights from the `OracleReportSanityChecker` at `refSlot` to apply the [per-report exit limit](#shared-iterator-mechanics), or its reports can revert on-chain.

#### TriggerableWithdrawalsBus

**New upgradable contract** deployed behind an [`OssifiableProxy`](https://github.com/lidofinance/core/blob/master/contracts/0.8.9/proxy/OssifiableProxy.sol), with the proxy admin set to the Aragon Agent. The queue holds state that must survive changes to the contract logic: intents queued but not yet processed, and the queue head and tail pointers. Its queue storage slots are already non-zero after use, so keeping the same storage avoids paying again for creating fresh slots (see [Storage slot reuse](#triggerablewithdrawalsbus)).

It stores the single FIFO queue of withdrawal request intents and exposes the full queue surface:

- **`addWithdrawalIntents`** — role-gated append; the WO is the only expected role holder, adding decoded report records to the tail of the queue in report order.
- **`processWithdrawalIntents`** — the permissionless execution entry point: pops exactly `count` intents from the head of the queue and executes them down the TWG → WithdrawalVault → EIP-7002 path, with the caller forwarding the per-request fee and naming a refund recipient for the unused remainder. If the queue holds fewer than `count` intents, the call reverts. If the popped intents exceed the remaining PWR or FWR limit of the WO consumer on the TWG, the whole call reverts and the queue is left unchanged.
- **`unprocessedIntentsCount` / `getWithdrawalIntents`** — views that let permissionless executors and monitoring tools inspect the queue before processing it; `getWithdrawalIntents` pages through the queued intents in execution order.
- **`clearWithdrawalIntents`** — an emergency handle that drops every unprocessed intent at once, gated by `CLEAR_WITHDRAWAL_INTENTS_ROLE` (see [Clearing the queue](#clearing-the-queue)).

```solidity
interface ITriggerableWithdrawalsBus {
    /// A single queued withdrawal request intent — not yet an EIP-7002 request.
    /// amount == 0  -> full withdrawal (FWR) once executed; counts as one validator
    ///                 against the TWG's FWR limit.
    /// amount  > 0  -> partial withdrawal (PWR) once executed; counts at amount
    ///                 against the TWG's PWR limit.
    struct WithdrawalIntent {
        uint64  amount;         // gwei; 0 = full withdrawal (FWR), > 0 = partial withdrawal (PWR).
        bytes   pubkey;         // validator pubkey
    }

    /// Called by the WO: append decoded report intents to the tail of the
    /// FIFO queue. Role-gated; the WO is the only expected holder of the role.
    function addWithdrawalIntents(WithdrawalIntent[] calldata intents) external;

    /// Permissionless — pop exactly `count` queued intents and execute each as an
    /// actual withdrawal request down the EIP-7002 path (TWG -> WithdrawalVault -> predeploy).
    /// Caller forwards the per-request fee; unused fee is refunded to `refundRecipient`.
    /// Reverts if the queue holds fewer than `count` intents, or if the batch exceeds
    /// the remaining TWG limits of the WO consumer.
    function processWithdrawalIntents(uint256 count, address refundRecipient) external payable;

    /// Number of intents waiting in the FIFO queue.
    function unprocessedIntentsCount() external view returns (uint256);

    /// Returns up to `limit` queued intents starting from position `offset` in execution order.
    /// `offset == 0` is the next intent `processWithdrawalIntents` will execute.
    function getWithdrawalIntents(uint256 offset, uint256 limit) external view returns (WithdrawalIntent[] memory);

    /// Gated by CLEAR_WITHDRAWAL_INTENTS_ROLE — drop all unprocessed intents
    /// (head := tail := 0). Nothing is sent to the TWG.
    function clearWithdrawalIntents() external;

    /// Emitted by addWithdrawalIntents.
    event WithdrawalIntentsAdded(uint256 firstIndex, uint256 count);

    /// Emitted by processWithdrawalIntents.
    event WithdrawalIntentsProcessed(uint256 firstIndex, uint256 count);

    /// Emitted by clearWithdrawalIntents.
    event WithdrawalIntentsCleared(uint256 clearedCount);
}
```

The queue offers no reordering or per-intent dismissal surface — requests execute strictly in submission order (see [Single FIFO queue](#single-fifo-queue)). The only exception is clearing the whole queue.

**Storage slot reuse.** Writing intents to storage dominates the gas cost of `submitReportData`. To save gas, the Bus reuses storage slots: processed intents are not zeroed, and once the queue is fully drained (`head == tail`), both pointers are reset to `0`, so the next report writes into slots that already hold non-zero values. Overwriting a non-zero slot is much cheaper than writing a fresh one (`SSTORE` from zero). `clearWithdrawalIntents` resets the pointers the same way.

##### Clearing the queue

`clearWithdrawalIntents` drops every unprocessed intent in one call. No intent is sent to the TWG, and no TWG limit is consumed.

- **Role.** `CLEAR_WITHDRAWAL_INTENTS_ROLE` is **not granted to any actor** at deployment and MUST NOT be held permanently by any EOA, multisig, committee or bot. Only the DAO uses it: a DAO vote grants the role to the Aragon Agent, calls `clearWithdrawalIntents`, and revokes the role in the same vote.
- **When to use it.** Queued intents can no longer be dismissed one by one, so this is the only way to stop requests that should not execute.
- **After clearing.** The cleared demand is not lost. The Oracle no longer counts the cleared intents in `inFlight(T)`, so the next WO report re-covers whatever withdrawal-queue and forced-exit demand is still open.

**Cost model.** The `processWithdrawalIntents` caller pays EIP-7002 fees for all WO-path requests. The forced-exit fee refund mechanism is removed.

#### TriggerableWithdrawalsGateway (TWG)

**Unified request path.** The TWG becomes the single entry point for **all** withdrawal requests — partial and full. A new `triggerWithdrawals` method carrying a per-request `amount` (`0` = FWR, `> 0` = PWR) is added, and the existing full-exit-only **`triggerFullWithdrawals` is removed**. The modules' `Ejector` contracts (`voluntaryEject` and strikes-based ejection via `ValidatorStrikes._ejectByStrikes`) migrate to `triggerWithdrawals`, while the VEBO's `triggerExits`, the other current consumer, is removed (see [WithdrawalsOracle](#withdrawalsoracle)):

```solidity
interface ITriggerableWithdrawalsGateway {
    struct WithdrawalIntent {
        uint64  amount;         // gwei; 0 = full withdrawal (FWR), > 0 = partial withdrawal (PWR).
        bytes   pubkey;         // dynamic type placed last, consistent with the queue's WithdrawalIntent
    }

    /// Processes all `intents` in order; reverts if they exceed the caller's remaining
    /// PWR limit (sum of PWR amounts) or FWR limit (number of FWRs) (no partial processing).
    /// Forwards each intent to the WithdrawalVault with the exact EIP-7002 fee and
    /// refunds any unused fee to `refundRecipient`.
    function triggerWithdrawals(
        WithdrawalIntent[] calldata intents,
        address refundRecipient
    ) external payable;
}
```

All callers go through this single entry point, and each draws from **its own** PWR and FWR limits (see the rate limiter below).

As part of this, it **drops `_notifyStakingModules`**: the current TWG calls back into staking modules whenever it triggers an exit, via the Staking Router's `onValidatorExitTriggered`, which in turn calls the module's `onValidatorExitTriggered`. This callback existed to support late-exit-penalty accounting, which is removed in this release. Exits triggered through the TWG no longer notify staking modules, so any module-side logic hanging off that notification stops firing.

**Rate limiter.** The single global count-based limit (`maxExitRequestsLimit`, `exitsPerFrame`, `frameDurationInSec`, measured in validator exits) is replaced with **per-consumer limits**. A consumer is the immediate caller of `triggerWithdrawals` (`msg.sender`): the `TriggerableWithdrawalsBus` for the WO path, and the `Ejector` of each staking module. Every consumer has two independent quotas with the same restoring-quota mechanics as today ([LIP-30, Appendix A](./lip-30.md#appendix-a--limit-implementation)):

- **PWR limit** — denominated in ETH (gwei). Each PWR consumes its `amountGwei`.
- **FWR limit** — denominated in validators. Each FWR consumes one unit, whatever the validator's balance or WC type.

The setter and getter are replaced:

```solidity
interface ITriggerableWithdrawalsGateway {
    struct LimitConfig {
        uint256 maxLimit;            // maximum quota that can be accumulated
        uint256 limitPerFrame;       // quota restored per frame
        uint256 frameDurationInSec;  // frame duration, in seconds
    }

    struct LimitInfo {
        uint256 maxLimit;
        uint256 limitPerFrame;
        uint256 frameDurationInSec;
        uint256 prevLimit;
        uint256 currentLimit;        // remaining quota; 0 if the limit is not set
    }

    /// Gated by TW_EXIT_LIMIT_MANAGER_ROLE.
    /// @param consumer Caller address the limits apply to.
    /// @param pwrLimit PWR quota, in gwei.
    /// @param fwrLimit FWR quota, in validators.
    function setConsumerLimits(
        address consumer,
        LimitConfig calldata pwrLimit,
        LimitConfig calldata fwrLimit
    ) external;

    function getConsumerLimitsFullInfo(address consumer) external view returns (
        LimitInfo memory pwrLimit,   // gwei
        LimitInfo memory fwrLimit    // validators
    );
}
```

`setExitRequestLimit` and `getExitRequestLimitFullInfo` are removed. The values stored in the global limit cannot be reinterpreted, so the upgrade MUST call `setConsumerLimits` for every consumer listed in [Initial limits](#initial-limits).

Four rules apply:

1. **Separate quotas.** A call consumes the sum of its PWR `amount`s from the caller's PWR quota and the number of its FWRs from the caller's FWR quota. Consumers never share quota.
2. **Unset means zero.** A consumer without configured limits has zero quota, so any non-empty call from it reverts. A zero PWR limit disables PWRs for that consumer.
3. **Max limit floors.** For each consumer, a non-zero PWR `maxLimit` MUST be ≥ `MAX_PWR_AMOUNT` (2016 ETH), and a non-zero FWR `maxLimit` is at least one validator by definition. The WO caps every PWR at `MAX_PWR_AMOUNT`, so a single request of either enabled type always fits once its quota has fully restored. These floors prevent the FIFO head from being permanently blocked by insufficient maximum quota capacity.
4. **Revert on exhaustion.** If a batch exceeds either remaining quota of the caller, the TWG reverts the whole transaction; there is no partial processing. Callers must size their batches to fit both remaining quotas.

**Pausability.** The new TWG remains pausable, as introduced in [LIP-30](./lip-30.md): `PAUSE_ROLE` is granted to the `CircuitBreaker` ([LIP-34](./lip-34.md)) and the DG Reseal Manager, and the TWG is registered in the `CircuitBreaker` with the same pauser committee as the current TWG.

##### Initial limits

The upgrade sets the following limits.

- **WO.** Each `maxLimit` holds **one full report**: the PWR `maxLimit` equals the [per-report sanity limit](#oraclereportsanitychecker) (6,400 ETH), the most one report made entirely of PWRs can carry, and the FWR `maxLimit` equals the [records-per-report cap](#withdrawalsoracle) (200 validators). The restore rates refill 57,600 ETH and 1,800 validators a day, exactly 9 full reports.
- **Modules.** Modules trigger **FWRs only**: their `Ejector` paths (`voluntaryEject` and strikes-based ejection) are full-exit only, and PWRs for module validators go through the WO. Their PWR limit is therefore **0**, so the TWG rejects any PWR from a module path. FWR limits are lower for `0x02` modules, whose validators can hold up to 2048 ETH each.

| Consumer (`msg.sender`)            | WC type | PWR `maxLimit`    | PWR restore   | FWR `maxLimit` | FWR restore          |
|------------------------------------|---------|-------------------|---------------|----------------|----------------------|
| WO (`TriggerableWithdrawalsBus`)   | mixed   | 6,400 ETH         | 32 ETH / 48 s | 200 validators | 1 validator / 48 s   |
| CSM (`Ejector`)                    | `0x01`  | 0 (PWRs disabled) | —             | 400 validators | 1 validator / 192 s  |
| CSM `0x02` (`Ejector`)             | `0x02`  | 0 (PWRs disabled) | —             | 150 validators | 1 validator / 384 s  |
| CMv2 (`Ejector`)                   | `0x02`  | 0 (PWRs disabled) | —             | 150 validators | 1 validator / 384 s  |

All non-zero limits satisfy the max limit floors. Any later change to a consumer's limits, including enabling PWRs for a module, requires a DAO vote.

#### StakingRouter

A new `partialWithdrawalsAllowed` field is added to `ModuleStateConfig` — whether the WO may accept PWRs for the module. It is `true` for CMv2 and `false` for all other modules, including CSM `0x02`. The setter is gated by `STAKING_MODULE_MANAGE_ROLE`; setting `true` requires `withdrawalCredentialsType == 0x02`.

```solidity
struct ModuleStateConfig {
    /// Other fields skipped for brevity ...

    uint8 withdrawalCredentialsType;
    /// Whether partial withdrawal requests (PWRs) are allowed for this module's validators.
    bool partialWithdrawalsAllowed; // new; uses one of the two reserved bytes, the struct stays in one slot
}

function setStakingModulePartialWithdrawalsAllowed(uint256 _stakingModuleId, bool _allowed) external;
```

The two exit-related hooks are removed:

- **`onValidatorExitTriggered`** — the TWG no longer notifies modules on exit, so this callback (and its module-interface counterpart) is deleted.
- **`reportValidatorExitDelay`** — the entry point through which the `ValidatorExitDelayVerifier` reported proven exit delays for penalty accounting; with penalties gone, nothing calls it.

Removing the hooks orphans their access-control grants, so the upgrade vote MUST also **revoke the corresponding roles**: `REPORT_VALIDATOR_EXIT_TRIGGERED_ROLE` from the TWG and `REPORT_VALIDATOR_EXITING_STATUS_ROLE` from the `ValidatorExitDelayVerifier`.

#### Staking Modules (NOR, SDVT, CSM, CSM `0x02`, CMv2)

It is proposed to keep the legacy **NOR** and **SDVT** modules unchanged.

For **CSM**, **CSM `0x02`** and **CMv2**, it is proposed to:
* **Add `getNodeOperatorTotalDepositedKeys(nodeOpId)`** — the WO compares a record's `keyIndex` with it to check that the key is deposited (see **Key resolution** in [WithdrawalsOracle](#withdrawalsoracle)).
* **Switch the `TriggerableWithdrawalsGateway` call** from `triggerFullWithdrawals` to `triggerWithdrawals`.
* **Remove `onValidatorExitTriggered` implementations** together with the EIP-7002 fee charge-back they drive — the hook becomes unreachable once the TWG stops notifying staking modules about validator exits.
* **Remove late-exit-penalty accounting** — the bookkeeping driven by `reportValidatorExitDelay`, including tracking proven exit delays and applying the corresponding penalties, since `StakingRouter.reportValidatorExitDelay` is removed.
* **Remove `isValidatorExitDelayPenaltyApplicable` and `exitDeadlineThreshold`** — the remaining `IStakingModule` methods of the exit-penalty system.

#### ValidatorExitDelayVerifier

**Removed entirely.** This contract verifies a CL state proof that a validator requested to exit is still active, computes how long the operator has been eligible to exit it, and reports the delay through `StakingRouter.reportValidatorExitDelay`. Once late-exit penalties are removed there is nothing to prove or report, so the contract and its `LidoLocator` registration are deleted. The off-chain Validator Late Prover Bot that produced these proofs is retired with it.

#### WithdrawalVault

The WithdrawalVault already supports EIP-7002 partial withdrawals (variable `amount`), so it needs no functional change. A new implementation is deployed with the new TWG as its authorized caller (an immutable constructor parameter).

#### LidoLocator

Register the new TWG address and the `TriggerableWithdrawalsBus` proxy address so the rest of the protocol resolves them after the upgrade, and **remove the `ValidatorExitDelayVerifier` entry**.

Add a `withdrawalsOracle()` getter for the WO. Keep the `validatorsExitBusOracle()` getter for backward compatibility and mark it **deprecated**. Both getters return the WO address.

#### OracleDaemonConfig

This release **adds the following keys** to the contract: the iterator parameter shared by all modules (see [Shared iterator mechanics](#shared-iterator-mechanics)), and CMv2's six Phase 3 active-rebalancing keys (see [Phase 3 — Active rebalancing](#phase-3--active-rebalancing) for their meaning):

| Key                                      | Type          | Default | Meaning                                                                                                                                                   |
|------------------------------------------|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `EXIT_ITERATION_CHUNK`                   | uint (ETH)    | 32      | Fixed unit of demand the iterator allocates per step.                                                                                                     |
| `ACTIVE_REBALANCING_ENABLED`             | bool          | —       | Global on/off for Phase 3.                                                                                                                                |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | —       | Max stake that may exit for rebalancing in one WO report.                                                                                                 |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | —       | Operator-level trigger: `currentStake` over `targetStake` as a share of `targetStake`.                                                                    |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | —       | Module-level trigger: the sum of over-target stake across all operators as a share of total module stake.                                                 |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | —       | Epochs since the operator's first validator `activation_epoch` before it counts toward `moduleStake`/`moduleTotalWeight` and participates in rebalancing. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | —       | Max ETH in transit across the protocol up to which Phase 3 may add withdrawals.                                                                           |

#### EasyTrack factories

The EasyTrack factories that submit exit request hashes to VEBO on behalf of Curated and sDVT Node Operators are **removed** in this release, and their `SUBMIT_REPORT_HASH_ROLE` is revoked. They depend on the hash-delivery flow, which the WO no longer has (see [Rationale](#removing-exit-requests-hash-delivery-via-easytrack)).

#### Active rebalancing config manager

A new contract, `ActiveRebalancingConfigManager`, is **added** that lets the CM Committee ([CMC](lip-33.md#cmc)) update the six `ACTIVE_REBALANCING_*` keys on `OracleDaemonConfig` (see [`OracleDaemonConfig`](#oracledaemonconfig)) directly. Updates take effect immediately: there is no motion or objection period, so the CMC can react at any time, e.g. switch Phase 3 off during an incident.

- **Caller** — only the CMC multisig can call the manager; any other caller MUST be rejected.
- **Allowed keys** — the manager MUST reject any key other than the six `ACTIVE_REBALANCING_*` keys. `OracleDaemonConfig` gates all keys behind a single `CONFIG_MANAGER_ROLE`, so the manager's key allowlist is the only thing that stops the CMC from changing other Oracle parameters.
- **Role** — the manager is granted `CONFIG_MANAGER_ROLE` on `OracleDaemonConfig`. The CMC multisig itself MUST NOT hold the role.
- **Initial values** — the keys are set by the DAO vote that enacts this LIP. The manager only updates existing keys.
- **Value validation** — the manager MUST validate every value set by the CMC against the rules below and revert otherwise. The `MIN_VALUE` and `MAX_VALUE` bounds for each key will be agreed upon before deployment and published.
- **Immutable configuration** — the CMC address and the `MIN_VALUE` and `MAX_VALUE` of every key are immutable and set only at deployment. To change any of them, a new manager is deployed, and a DAO vote moves `CONFIG_MANAGER_ROLE` to it.

| Key                                      | Type          | Allowed values                    | Notes                                                                                                    |
|------------------------------------------|---------------|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| `ACTIVE_REBALANCING_ENABLED`             | bool          | `true` / `false`                  | No bound; the CMC can switch Phase 3 on and off.                                                         |
| `ACTIVE_REBALANCING_RATE_LIMIT`          | uint (ETH)    | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Upper bound caps how much stake rebalancing can exit per report.                                         |
| `ACTIVE_REBALANCING_OPERATOR_EXCESS_BP`  | uint (bp)     | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound keeps small deviations from triggering rebalancing.                                          |
| `ACTIVE_REBALANCING_MODULE_EXCESS_BP`    | uint (bp)     | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound keeps small deviations from triggering rebalancing.                                          |
| `ACTIVE_REBALANCING_GRACE_PERIOD_EPOCHS` | uint (epochs) | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Lower bound protects newly onboarded operators; upper bound limits how long an operator can stay exempt. |
| `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`  | uint (ETH)    | `MIN_VALUE` ≤ value ≤ `MAX_VALUE` | Upper bound limits how far rebalancing can push the ETH in transit.                                      |

### Triggerable Withdrawals Bus Bot

It is proposed to develop a new off-chain bot that monitors the `TriggerableWithdrawalsBus` and processes withdrawal intents as soon as they appear in the queue:

- **Rate-limit aware.** Before each call, the bot reads the WO consumer's remaining TWG limits (`getConsumerLimitsFullInfo` for the `TriggerableWithdrawalsBus` address) and sets `count` so that both the sum of the batch's PWR amounts and the number of its FWRs fit into them (see the [rate limiter rules](#triggerablewithdrawalsgateway-twg)).
- **Fee-capped.** The bot processes intents only while the EIP-7002 request fee is below the maximum fee set in its config. During a fee spike it pauses and resumes once the fee drops, so short-term spikes delay execution instead of increasing its cost.

The bot is a convenience, not a trust assumption: `processWithdrawalIntents` stays permissionless, so anyone can process the queue at the current fee while the bot is paused or offline.

## Security Considerations

- **Interference / DDoS by public callers.** The single FIFO queue keeps request order fixed by the Oracle report and avoids the FWR-replay attack surface.
- **PWR/FWR concurrency for one validator.** The CL rejects an FWR while the validator has an unprocessed PWR. The FWR fee is lost and the request must be sent again. **The WO MUST NOT issue an FWR for a validator that has an in-flight PWR** — in the `TriggerableWithdrawalsBus` queue, in the EIP-7002 system contract queue, or in the CL `pending_partial_withdrawals` (see [No FWR over an unprocessed PWR](#shared-iterator-mechanics)). It may use an FWR only after the PWR has cleared all of them. A PWR from the same report is instead replaced by the FWR. The WO also never selects a validator that already has an in-flight FWR (see [No request over an in-flight FWR](#shared-iterator-mechanics)).
- **Module FWR / Oracle PWR race.** A Node Operator may independently request an FWR through the CMv2 module's `Ejector`, racing an Oracle PWR for the same validator. The outcome depends on which request the CL processes first: if the FWR is processed first, the validator's exit is initiated and the CL ignores the later PWR; if the PWR is already pending, the CL ignores the FWR. Either way, the ignored request still consumes its fee and quota. The initiating operator is responsible for this race and any wasted fee or quota. Even without a race, an honest PWR blocks the operator's own exit of that validator, by `Ejector` FWR or by voluntary exit, until the pending partial is processed (at least ~27 hours), and the Oracle can keep selecting the same large validator in later reports while WQ demand stays high. For an honest Oracle this is limited interference and operational risk, and it is accepted.
- **Exit blocking by a compromised Oracle quorum.** The same CL rule can be abused on purpose. While a validator has a pending partial withdrawal, the CL rejects an FWR for it, and also a signed voluntary exit. A compromised Oracle quorum can therefore submit small PWRs against CMv2 validators to keep entries in `state.pending_partial_withdrawals`. As long as they stay there, Node Operators cannot exit those validators through the module's `Ejector` or with their own exit messages. The attack has limits:
  - every PWR is at least `MIN_PWR_AMOUNT` (1 ETH) and counts against the WO consumer's PWR limit on the TWG and the per-report sanity limit, and a report holds at most 200 records. One PWR per validator per report is an Oracle rule only; the WO does not check it on-chain;
  - PWRs are accepted only for modules with `partialWithdrawalsAllowed` (CMv2). The CL creates a pending partial only for a `0x02` validator whose balance is above `MIN_ACTIVATION_BALANCE` plus its pending partials. It withdraws the requested amount or that excess, whichever is smaller, so a 1 ETH request can withdraw far less than 1 ETH. The withdrawn ETH goes to the `WithdrawalVault`, so funds are delayed, not lost;
  - the attack is visible on-chain, since every request comes from a WO report and goes through the `TriggerableWithdrawalsBus`.

  **Mitigation:** pause the WO and the TWG via the `CircuitBreaker` (see [WithdrawalsOracle](#withdrawalsoracle) and [TWG](#triggerablewithdrawalsgateway-twg)). The compromised quorum then cannot queue new intents, and queued PWRs stop reaching the EIP-7002 contract. Already pending partials leave the CL queue once processed, and after that Node Operators can again exit with signed voluntary exit messages. The DAO then clears the queue (see [Clearing the queue](#clearing-the-queue)), rotates the compromised Oracle members, and resumes the WO and the TWG. Pausing the TWG also stops the modules' `Ejector` FWRs, and pausing the WO stops Oracle exits for WQ demand, until they are resumed. This residual risk is accepted: it needs a compromised Oracle quorum, it is rate-limited, and it causes only a temporary, recoverable delay of exits, not a loss of funds.
- **Oracle withdrawal / consolidation race.** The Oracle treats a validator as a consolidation source only once it appears in `state.pending_consolidations`. A PWR or FWR issued while the validator's consolidation is still pending in the `ConsolidationBus` or the EIP-7251 request queue makes the CL reject the consolidation and waste its fee, so the consolidation has to be resubmitted. This risk is accepted since consolidations are coordinated with Node Operators, and after the end of the CMv1 -> CMv2 migration, consolidations should be rare.
- **PWRs to non-PWR modules.** A PWR for a CSM `0x02` validator cannot be dismissed once queued without a DAO vote clearing the whole queue (see [Clearing the queue](#clearing-the-queue)), and its effect on CSM stake and bond accounting would be hard to unwind. The WO therefore enforces `partialWithdrawalsAllowed` on-chain instead of relying on the off-chain Oracle.
- **Undeposited keys and module relabelling.** The per-report sanity limit and the `partialWithdrawalsAllowed` check both trust the `moduleId` written in the record, and the only link between that `moduleId` and the validator is the module's key registry. Modules store added keys without validating them, so an operator can add the pubkey of another module's validator as its own unused key. Without a deposit check, a dishonest Oracle quorum colluding with one such operator could then (a) list `0x02` validators under a `0x01` module, where each FWR weighs 32 ETH instead of 2048 ETH, and get a report accepted with up to 64 times the stake the per-report limit allows; or (b) list a validator of a non-PWR module (e.g. CSM `0x02`) under CMv2 and queue a PWR for it. In the current VEBO, the operator can remove the keys right after the report, and the events point at the colluding operator instead of the affected ones. No ETH leaves Lido's withdrawal credentials, but the stake loses rewards while it goes through the exit and deposit queues, and a queued EIP-7002 request cannot be cancelled. The WO therefore accepts only deposited keys (see [Key resolution](#withdrawalsoracle)): a deposited key cannot be removed or replaced, so the operator can no longer choose which pubkey a record resolves to. The remaining assumption lies on the deposit path: a module must not deposit a key that duplicates an existing Lido validator of another module.
- **Per-consumer TWG limits.** Each consumer has its own quota, so a compromised or malfunctioning module `Ejector` can exhaust only its own limits and cannot block WO-path withdrawals or another module's ejections. The PWR limit, in ETH, caps how much stake partial withdrawals can move per frame. The FWR limit is counted in validators, so the stake it bounds depends on the consumer's WC type: up to ~32 ETH per FWR for `0x01` validators and up to 2048 ETH per FWR for `0x02` validators. The limits for `0x02` consumers are set lower in validator terms to account for this (see [Initial limits](#initial-limits)). Module consumers get a zero PWR limit, so the TWG itself rejects PWRs from module paths. For enabled withdrawal types, the max-limit floors prevent the WO queue head from being permanently blocked by insufficient maximum quota capacity: the head intent fits once the corresponding quota has fully restored.
- **EIP-7002 fee risk.** Modeling of normal usage shows that high fees are unlikely at realistic batch sizes. Short-term spikes are absorbed by the Triggerable Withdrawals Bus Bot's maximum-fee threshold. If all consumers use their maximum TWG limits at the same time, the fee can briefly become prohibitive. This is unlikely and only delays requests until the fee decays. See [EIP-7002 Partial Withdrawal Economics](https://hackmd.io/G82dyK7lQZWmO9vYNJ7fjA?view#EIP-7002-Fee-Dynamics).
- **Migration safety.** The explicit `ACTIVE_REBALANCING_ENABLED` switch ensures active rebalancing cannot interfere with migration sequencing.
- **Active rebalancing: known limitations.** The Oracle models only how the ETH in transit is split across modules, not which CMv2 operators receive it, and it assumes the `StakingRouter` allocation does not change before the ETH is deposited. The following effects are accepted, bounded by the [ETH-in-transit budget](#eth-in-transit-budget), and mitigated manually by the CMC through the rebalancing parameters:
  - **Allocation drift.** If the WQ, the module shares or the module limits change before the ETH is deposited, less of it reaches CMv2 than `moduleInTransit` predicted. Once that ETH leaves transit, the targets drop and rebalancing can withdraw again from operators it has already reduced.
  - **Stake leaving CMv2.** The `StakingRouter` deposits into the least-filled modules first, up to their share limits, so ETH withdrawn from CMv2 can go to other modules. `moduleInTransit` predicts this, so the targets drop with the module, and Phase 3 keeps reducing over-target operators until the module shrinks to the level of its under-filled operators.
  - **Recipient capacity.** The Oracle does not check that the under-target operators can take more stake (free keys, top-up headroom, the top-up allocation flag of [LIP-33](./lip-33.md#top-up-allocation-switch), a target limit). A Node Operator can reduce its capacity at any time. Stake withdrawn for an operator without capacity is deposited back to other operators, often the ones it was taken from, and the cycle repeats once per round trip of the ETH while the deviation persists.
  - **Migration consolidations.** Consolidations from CMv1 to CMv2 place stake on the operator chosen for the migration, not by weight, and move the external stake of a group onto one sub-operator. Phase 3 SHOULD stay disabled until the migration ends.
- **Weight and stake manipulation.** A Node Operator can change the inputs of Phase 3 on its own: raise its weight right before a WO `refSlot` and lower it afterwards (fee discount and bonding ratio changes apply to the weight immediately; see [LIP-42](./lip-42.md#stake-allocation-weight-manipulation-via-cancelled-requests)), lock LDO to boost the weight of its whole `OperatorGroup`, or change its group's external stake by exiting CMv1 validators. Each change can make other operators over-target and cost them stake and rewards during the exit and deposit queues, plus EIP-7002 fees paid by the protocol. Operators whose weight does not yet reflect slashing or strikes are a similar case. The [ETH-in-transit budget](#eth-in-transit-budget) limits both how much each report withdraws and how much can be in transit before earlier withdrawals are redeposited, so repeated changes cannot add withdrawals faster than the ETH returns. The CMC can stop new rebalancing requests at any moment through the [Active rebalancing config manager](#active-rebalancing-config-manager): switch `ACTIVE_REBALANCING_ENABLED` off, lower `ACTIVE_REBALANCING_RATE_LIMIT` or `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT`, or raise the thresholds. This stops a malicious manipulation as soon as it is detected. Rebalancing intents already queued in the `TriggerableWithdrawalsBus` still execute, unless the DAO clears the whole queue (see [Clearing the queue](#clearing-the-queue)). The operator is then addressed through the usual CMC and DAO procedures, such as the [General Delayed Penalty](./lip-33.md#general-penalty-with-confirmation).
- **Grace period.** Excluding new operators from the rebalancing calculation entirely (no contribution to `moduleStake`/`moduleTotalWeight`, not ranked, not targeted) prevents them from inducing immediate rebalancing pressure right after onboarding. Residual risk: a drained operator can be re-onboarded under a fresh Node Operator id and re-receive stake through normal deposit allocation while immune to rebalancing for the grace window. This requires CMC to add the new Node Operator to an `OperatorGroup` via Easy Track (see [LIP-33](./lip-33.md#operator-addition-to-operatorgroup)) and is further bounded by the [ETH-in-transit budget](#eth-in-transit-budget): at most `ACTIVE_REBALANCING_RATE_LIMIT` per report and at most `ACTIVE_REBALANCING_MAX_ETH_IN_TRANSIT` in transit.

## Failure Modes

- **Short EIP-7002 fee spike** — the Triggerable Withdrawals Bus Bot pauses while the fee is above its configured maximum and resumes once it drops; queued intents wait, delaying WQ fulfillment. Anyone can still process the queue at the current fee.
- **Sustained EIP-7002 fee spike** — the Triggerable Withdrawals Bus Bot stays paused and queued intents wait for the duration of the spike, delaying WQ fulfillment. Mitigation: monitor execution-layer withdrawal-request fees and, if the delay becomes unacceptable, process the queue at the current fee (the call is permissionless) or raise the bot's maximum fee.
- **TWG limit exhausted** — calls from the consumer whose PWR or FWR limit is exhausted revert until that quota restores. For the WO path, `processWithdrawalIntents` reverts and queued intents stay at the head of the queue; because the queue is FIFO, an exhausted FWR limit also holds back PWRs queued behind the head FWR (and vice versa). Other consumers are unaffected, since every consumer has its own limits.
- **No-op requests** (a validator is already exiting, slashed, or is otherwise unaffected) — there is **no per-intent dismissal mechanism**. Every queued request MUST still be executed before the FIFO can advance, even when the CL will not apply it. Only a DAO vote can drop queued intents, and only by clearing the whole queue (see [Clearing the queue](#clearing-the-queue)).
- **Faulty WO report** — queued intents can be executed by anyone, while clearing the queue requires a DAO vote. As an emergency measure, the WO and the TWG are paused via the `CircuitBreaker`. This stops new reports and all withdrawal requests, including those of the modules' `Ejector` contracts, until the DAO clears the queue and resumes the TWG.
- **Exit blocking via PWRs** — a compromised Oracle quorum keeps pending partial withdrawals on CMv2 validators, so their FWRs and voluntary exits are rejected by the CL. Mitigation: pause the WO and the TWG, so the compromised quorum cannot submit new reports and queued PWRs stop reaching the EIP-7002 contract; then clear the queue and rotate the Oracle members by DAO vote (see [Security Considerations](#security-considerations)).

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

<!-- my monkey

   w  c(..)o w
    \__(-)__/
       /\
      /  \
     w   w

-->
