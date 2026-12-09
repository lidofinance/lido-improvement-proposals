---
lip: 48
title: Upgrade Meta - Lido Core + Staking Modules Phase 2
status: WIP
author: Dmitry Gusakov (@dgusakov)
discussions-to: TBD
created: 2026-12-09
---

# LIP-48. Upgrade Meta: Lido Core + Staking Modules Phase 2

## Simple Summary

This is a meta LIP. It lists the LIPs that make up the Lido Core + Staking Modules Phase 2 release. It adds no new design. The included LIPs specify the changes.

## Motivation

The Lido Core + Staking Modules Phase 2 release covers the core protocol, the oracles, and the staking modules. It is described across several LIPs that depend on one another and are planned to ship together. A single list makes it clear what the release includes and how its parts relate.

The release builds on the previous one: [LIP-33](./lip-33.md) (Community Staking Module v3 and Curated Module v2) and [LIP-35](./lip-35.md) (Staking Router v3).

## Specification

### Included LIPs

| LIP | Title | Scope |
| --- | --- | --- |
| [LIP-38](./lip-38.md) | Withdrawals Oracle and Active Rebalancing | Reworks the Validators Exit Bus Oracle into the Withdrawals Oracle, which requests full and partial withdrawals via EIP-7002 instead of pre-signed exit messages. Removes late-exit penalties and exit requests hash delivery via Easy Track. Adds rate-limited Active Rebalancing for Curated Module v2. |
| [LIP-39](./lip-39.md) | Lean Oracle Rebase Sanity Check | Replaces the negative CL rebase allowance and positive rebase smoothing with one range model. Exceptional rebases need an independent second opinion. Accepted reports are settled in full. |
| [LIP-42](./lip-42.md) | Curated Module v2 Phase 2. ValMart | Adds the Validator Market to Curated Module v2: custom fees, additional bond, LDO lock, and Node Operator strikes, all of which change the stake allocation weight. Also includes technical and operational improvements to Curated Module v2 and CSM. |
| [LIP-44](./lip-44.md) | Optimistic Top-Ups for 0x02 Validators | Lets top-ups to `0x02` validators go through a new Deposit Security Module soon after the seed deposit, before the validator is active. Removes `TopUpGateway`. |
| [LIP-45](./lip-45.md) | Core and Oracle Hardening | Fixes known issues in the Withdrawal Queue, the oracle's source of validator keys, deposit pause replay, and the sanity checker's activation limit. Renames `refSlot` to `frameRef`. |

### Prerequisites

[LIP-43](./lip-43.md): Ensuring Compatibility with Ethereum’s Glamsterdam Upgrade, must be implemented before the release.

### Dependencies

- [LIP-42](./lip-42.md) relies on [LIP-38](./lip-38.md): partial withdrawals require new balance tracking in Curated Module v2, and the late-exit penalty is removed.
- [LIP-38](./lip-38.md) Active Rebalancing uses Curated Module v2 operator weights, which [LIP-42](./lip-42.md) makes adjustable through ValMart and strikes.
- [LIP-44](./lip-44.md) requires [LIP-42](./lip-42.md).
- [LIP-45](./lip-45.md) requires [LIP-39](./lip-39.md) (replacement sanity checker) and [LIP-44](./lip-44.md) (new Deposit Security Module).

### Scope changes

The included LIPs are the scope of the release. A change to the scope is made by updating this LIP.

## Links

- [LIP-33. Community Staking Module v3 and Curated Module v2](./lip-33.md)
- [LIP-35. Staking Router v3](./lip-35.md)
- [LIP-38. Withdrawals Oracle and Active Rebalancing](./lip-38.md)
- [LIP-39. Lean Oracle Rebase Sanity Check](./lip-39.md)
- [LIP-42. Curated Module v2 Phase 2. ValMart](./lip-42.md)
- [LIP-43. Ensuring Compatibility with Ethereum’s Glamsterdam Upgrade](./lip-43.md)
- [LIP-44. Optimistic Top-Ups for 0x02 Validators](./lip-44.md)
- [LIP-45. Core and Oracle Hardening](./lip-45.md)

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
