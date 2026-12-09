# NAND wear leveling

*Writing sample: High-level specification*

- *Audience: Product teams, firmware engineers, and test engineers*
- *Purpose: Show how to specify what a feature must achieve*
- *Skills: Requirements writing and technical specification*

| Field | Detail |
|-------|--------|
| Version | 1.1 |
| Owner | Firmware architecture team |
| Status | Approved |
| Date | 9 December 2026 |

## Summary

Wear leveling keeps every NAND flash block in a drive aging at about the same rate. This lets the drive reach its rated endurance instead of failing early because a few blocks wore out. This document states what the feature must achieve. The firmware design documents describe how.

## Problem

Each NAND block survives only a limited number of program/erase (P/E) cycles, and real workloads are uneven. Some data changes constantly. Other data is written once and kept for years. Left alone, the drive keeps recycling the same small set of free blocks, while blocks holding long-lived data sit idle. A few blocks wear out while most still have plenty of life left.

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

The drive measures wear as the number of P/E cycles each block has completed. P/E count is only a stand-in for wear: blocks vary from the factory, so two blocks with the same count can differ in health. This specification uses P/E count and leaves room for later policies based on block health, such as bit error rates.

Wear is leveled within a scope set per product: per plane, per die, or across the whole drive. Every wear-gap limit in this document applies within that scope.

Blocks used in single-level cell (SLC) mode as a write cache wear less per cycle than blocks used in their native mode. Each product sets how SLC-mode cycles are counted, and whether SLC-mode and native blocks are leveled as separate pools.

The drive tracks the wear of every block and uses that information in four ways.

1. **Wear-aware placement.** Short-lived data goes to less-worn blocks, which absorb the P/E cycles. Long-lived data goes to more-worn blocks so they can rest. Blocks near the end of their life do not hold long-lived data, because worn blocks keep data for a shorter time.
2. **Relocating long-lived data.** When long-lived data keeps fresh blocks out of use for too long, the drive moves it to more-worn blocks and returns the fresh blocks to use. The target blocks must stay below the wear level at which blocks stop holding long-lived data, which is set per product. This runs in the background within a fixed budget and yields to user activity. It still makes a guaranteed minimum of progress, so sustained load cannot stall it indefinitely.
3. **Protecting wear records.** Wear records are saved so that they survive sudden power loss. See [Wear record protection](#wear-record-protection).
4. **Reporting.** The drive reports its wear to the host and warns well before end of life.

## Wear record protection

Wear records are the basis for every placement and relocation decision, so the drive protects them as follows.

- **When records are saved.** The drive saves wear records to NAND before any block completes more P/E cycles than the save interval since the last save, and on a clean shutdown. A trigger based only on time or on drive-wide activity doesn't meet this requirement, because a heavily used block could exceed the interval. The interval is a per-product setting.
- **Recovery after power loss.** At startup, the drive reads the most recent valid record for each block. It then adds an allowance for the P/E cycles that could have happened since that record was saved.
- **The bound for each power loss.** The recovered value is never below the true value. Each power loss adds no more than one save interval to a block's over-count.
- **The lifetime limit.** Over-count from repeated power losses must not grow without limit. The total over-count of any block over the drive's life stays within a per-product limit.
- **Saves in progress.** Both bounds hold even if power fails while a save is in progress, so that the last valid record is one generation older, and even if P/E cycles continue while a save is being written.
- **If no valid record exists.** If the records for some blocks are damaged, the drive treats those blocks as having the highest wear among blocks with valid records. If no block has a valid record, the drive uses a per-product default value. In both cases, the drive reports the event to the host, and the wear it reports, such as the Non-Volatile Memory Express (NVMe) Percentage Used value, includes the assumed values.

## Decisions set per product

This specification deliberately gives no numeric values for these settings. Each product sets the following to match its NAND type and market, in configuration rather than in firmware code:

- The scope of leveling: per plane, per die, or across the whole drive.
- How SLC-mode cycles are counted and weighted, and whether SLC-mode and native blocks form separate pools.
- How large a wear gap is tolerated before relocation starts, when it stops, and when it is forced regardless of load.
- The write and delay budget for background work.
- The wear level above which blocks no longer hold long-lived data, and the policy late in life when most blocks are past it.
- How often wear records are saved, and the lifetime limit on over-count from power losses.
- The default wear value used when no valid wear record exists.
- When the end-of-life warning is raised.

## Interfaces

- **Garbage collection** carries out the relocations that wear leveling requests. Wear leveling decides which data moves and to which blocks. Garbage collection decides when, provided that it completes each relocation within the deadline that wear leveling sets.
- **Bad-block management** removes retired blocks from wear statistics. End-of-life warnings take spare-block levels into account as well as wear.
- **Read-disturb handling and retention refresh** also move data and erase blocks. Their P/E cycles count toward each block's wear, and the data they move follows the same placement rules.

## Success criteria

The feature is complete when endurance testing passes on standard client and enterprise workloads, as defined in JEDEC JESD219, and on one worst case: a drive mostly full of unchanging data with a small region rewritten constantly. Testing must show that:

- the gap between the most-worn and least-worn blocks stays within product limits throughout;
- the drive reaches its rated endurance, measured as defined in JEDEC JESD218;
- at rated endurance, data written under the placement policy meets the product's data retention requirement;
- wear-leveling overhead stays within its write and delay budgets;
- after each power loss, recovered wear records are never below the true value, and each block's over-count grows by no more than one save interval;
- after repeated power-loss tests, including power loss during a save, each block's total over-count stays within the product's lifetime limit.

## Glossary

- **Block:** the smallest unit of NAND that can be erased. It contains many pages.
- **P/E cycle:** one program/erase cycle, that is, one erase of a block followed by new writes. Both programming and erasing wear the cells, and each block survives only a limited number of P/E cycles.
- **Endurance:** how much data a drive can write over its life, usually expressed as terabytes written (TBW) or drive writes per day (DWPD). Endurance depends on write amplification, which wear leveling itself increases. That's why the goals of even wear and low cost pull against each other.
- **Wear:** the damage a block accumulates through P/E cycles.
- **Wear record:** the stored P/E count of each block.
- **Over-count:** how far a recovered wear record is above the block's true P/E count.
- **SLC mode:** using a block to store one bit per cell, often as a fast write cache. Blocks wear less per cycle in SLC mode.
- **Garbage collection:** reclaiming blocks that contain mostly stale data.
- **Long-lived data:** data that is written once and rarely changes.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
