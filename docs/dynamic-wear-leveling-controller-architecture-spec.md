# Wear leveling: high-level specification

*Writing sample: High-level specification*

| Field | Detail |
|-------|--------|
| Version | 1.0 |
| Owner | Firmware architecture team |
| Status | Approved |
| Date | 4 December 2026 |

## Summary

Wear leveling keeps every NAND flash block in a drive aging at about the same rate. This lets the drive reach its rated endurance instead of failing early because a few blocks wore out. This document states what the feature must achieve. The firmware design documents describe how.

## Who this is for

- **Product teams** use this document to understand what the feature promises and which settings they control.
- **Firmware engineers** use it as the basis for design.
- **Test engineers** use it to plan verification. The success criteria at the end are written to be testable.

## Problem

Each NAND block survives only a limited number of erase cycles, and real workloads are uneven. Some data changes constantly. Other data is written once and kept for years. Left alone, the drive keeps recycling the same small set of free blocks, while blocks holding long-lived data sit idle. A few blocks wear out while most still have plenty of life left.

## Goals and non-goals

**Goals**, in priority order when they conflict:

1. **Reliable wear records.** Wear history survives power loss and is never under-reported.
2. **Full endurance.** The drive reaches its rated endurance on standard workloads and on realistic worst cases.
3. **Even wear.** No block wears much faster or slower than the rest, for the drive's whole life.
4. **Low cost.** Extra writes and added delay from wear leveling stay within defined budgets.

**Non-goals**

- Raising endurance beyond what the NAND supports.
- Bad-block handling and garbage collection. Both have their own specifications. The interfaces with them are listed below.

## Approach

The drive measures wear as the number of erase cycles each block has completed. It tracks the wear of every block and uses that information in four ways.

1. **Wear-aware placement.** Short-lived data goes to less-worn blocks, which absorb the erase cycles. Long-lived data goes to more-worn blocks so they can rest. Blocks near the end of their life do not hold long-lived data, because worn blocks keep data for a shorter time.
2.  **Relocating long-lived data.** When long-lived data keeps fresh blocks out of use for too long, the drive moves it to more-worn blocks and returns the fresh blocks to use. The target blocks must stay below the wear level at which blocks stop holding long-lived data, which is set per product. This runs in the background within a fixed budget and yields to user activity. It still makes a guaranteed minimum of progress, so sustained load cannot stall it indefinitely.
3. **Protecting wear records.** Wear records are saved so that they survive sudden power loss. See [Wear record protection](#wear-record-protection).
4. **Reporting.** The drive reports its wear to the host and warns well before end of life.

## Wear record protection

Wear records are the basis for every placement and relocation decision, so the drive protects them as follows.

- **When records are saved.** The drive saves wear records to NAND at regular intervals, measured in erase cycles per block, and on a clean shutdown. The interval is a per-product setting.
- **Recovery after power loss.** At startup, the drive reads the most recent saved record for each block. It then adds an allowance for the erase cycles that could have happened since that record was saved.
- **The bound.** The allowance for a block never exceeds the save interval. The recovered value is therefore never below the true value, and never above it by more than one save interval.
- **If no valid record exists.** If the saved records are damaged, the drive treats the affected blocks as having the highest wear seen on the drive, and reports the event to the host.

## Decisions set per product

This specification deliberately gives no numeric values for these settings. Each product sets the following to match its NAND type and market, in configuration rather than in firmware code:

- How large a wear gap is tolerated before relocation starts, when it stops, and when it is forced regardless of load.
- The write and delay budget for background work.
- The wear level above which blocks no longer hold long-lived data, and the policy late in life when most blocks are past it.
- How often wear records are saved.
- When the end-of-life warning is raised.

## Interfaces

- **Garbage collection** carries out the relocations that wear leveling requests. The two specifications must agree on who decides when their choices conflict.
- **Bad-block management** removes retired blocks from wear statistics. End-of-life warnings take spare-block levels into account as well as wear.

## Success criteria

The feature is complete when endurance testing passes on standard client and enterprise workloads, and on one worst case: a drive mostly full of unchanging data with a small region rewritten constantly. Testing must show that:

- the gap between the most-worn and least-worn blocks stays within product limits throughout;
- the drive reaches its rated endurance;
- wear-leveling overhead stays within its write and delay budgets;
- after repeated power-loss tests, recovered wear records are never below the true value and never above it by more than one save interval.

## Glossary

- **Block:** the smallest unit of NAND that can be erased. It contains many pages.
- **Erase cycle:** one erase of a block, followed by new writes. Each block survives only a limited number of them.
- **Endurance:** how much data a drive can write over its life.
- **Wear:** the damage a block accumulates through erase cycles.
- **Wear record:** the stored count of how worn each block is.
- **Garbage collection:** reclaiming blocks that contain mostly stale data.
- **Long-lived data:** data that is written once and rarely changes.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
