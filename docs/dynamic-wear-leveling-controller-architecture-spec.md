# Wear leveling: high-level specification

*Writing sample: High-level specification*

## Summary

Wear leveling keeps every NAND block in the drive aging at about the same rate, so the drive reaches its rated endurance instead of failing early because a few blocks wore out. This document states what the feature must achieve. The firmware design documents describe how.

## Problem

Each NAND block survives only a limited number of erase cycles, and real workloads are uneven. Some data changes constantly; other data is written once and kept for years. Left alone, the drive keeps recycling the same small set of free blocks while blocks holding long-lived data sit idle. A few blocks wear out while most still have plenty of life left.

## Goals and non-goals

**Goals**, in priority order when they conflict:

1. **Reliable wear records.** Wear history survives power loss and is never under-reported.
2. **Full endurance.** The drive reaches its rated endurance on standard workloads and on realistic worst cases.
3. **Even wear.** No block wears much faster or slower than the rest, for the drive's whole life.
4. **Low cost.** Extra writes and added latency from wear leveling stay within defined budgets.

**Non-goals**

- Raising endurance beyond what the NAND supports.
- Bad-block handling and garbage collection. Both have their own specifications; the interfaces with them are listed below.

## Approach

The drive tracks how worn each block is and uses that in four ways.

1. **Wear-aware placement.** Short-lived data goes to less-worn blocks, which absorb the erase cycles. Long-lived data goes to more-worn blocks so they can rest. Blocks near end of life do not hold long-lived data, because worn blocks retain data for a shorter time.
2. **Relocating long-lived data.** When long-lived data keeps fresh blocks out of rotation for too long, the drive moves it to more-worn blocks and returns the fresh blocks to use. This runs in the background within a fixed budget and yields to user activity. It still makes a guaranteed minimum of progress, so sustained load cannot stall it indefinitely.
3. **Protecting wear records.** Wear records are saved so that they survive sudden power loss. When a record is uncertain, the drive assumes slightly more wear, never less, and by a bounded amount.
4. **Reporting.** The drive reports its wear to the host and warns well before end of life.

## Decisions set per product

Each product sets these to match its NAND type and market, in configuration rather than firmware code:

- How large a wear gap is tolerated before relocation starts, when it stops, and when it is forced regardless of load.
- The write and latency budget for background work.
- The wear level above which blocks no longer hold long-lived data, and the policy late in life when most blocks are past it.
- When the end-of-life warning is raised.

## Interfaces

- **Garbage collection** carries out the relocations that wear leveling requests. The two specifications must agree on who decides when their choices conflict.
- **Bad-block management** removes retired blocks from wear statistics. End-of-life warnings take spare-block levels into account as well as wear.

## Success criteria

The feature is complete when endurance testing passes on standard client and enterprise workloads and on one worst case: a drive mostly full of unchanging data with a small region rewritten constantly. Testing must show that:

- the gap between the most-worn and least-worn blocks stays within product limits throughout;
- the drive reaches its rated endurance;
- wear-leveling overhead stays within its write and latency budgets;
- after repeated power-loss tests, wear records are never below the true value and only slightly above it.

## Open questions

- How should SLC-cache blocks be leveled, and how much should an SLC-mode erase count toward a block's wear?
- Which default limits suit QLC products, given their lower endurance and shorter data retention?
- Should wear statistics appear in the end-user health tool, or only for support teams?

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
