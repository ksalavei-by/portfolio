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

**Revision history**

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 4 December 2026 | First approved version |
| 1.1 | 9 December 2026 | Added power-loss bounds tied to rated unsafe shutdowns, a conservative fallback for damaged records, leveling scope, SLC-mode pools, a data retention criterion, and other sources of P/E cycles |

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

Goals 2, 3, and 4 pull against each other. Wear leveling adds writes of its own, which increase write amplification. Those writes even out wear, but they also use up endurance and add cost.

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

- **When records are saved.** The drive saves wear records to NAND before any block completes more P/E cycles than the save interval since the last completed save, and on a clean shutdown. A save that power loss interrupts doesn't count as completed. A trigger based only on time or on drive-wide activity doesn't meet this requirement, because a heavily used block could exceed the interval. The interval is a per-product setting.
- **Recovery after power loss.** At startup, the drive recovers each block's P/E count, starting from the last completed save. The firmware design documents describe the method. Adding an allowance for the P/E cycles since that save meets the bound for each power loss, but not, by itself, the lifetime limit, because the over-count would add up across power losses.
- **The bound for each power loss.** The recovered value is never below the true value. Each power loss adds no more than one save interval to a block's over-count.
- **The lifetime limit.** Over-count from repeated power losses must not grow without limit. Up to the product's rated number of unsafe shutdowns, the total over-count of any block stays within a per-product limit. The drive counts unsafe shutdowns in the Non-Volatile Memory Express (NVMe) Unsafe Shutdowns value. Beyond the rated number, the bound for each power loss and the rule against under-reporting still apply, but the lifetime limit may be exceeded.
- **Saves in progress.** Both bounds hold even if power fails while a save is in progress, so that the last completed save is one generation older, and even if P/E cycles continue while a save is being written.
- **If a record is damaged.** If the records for some blocks are damaged, the drive treats each of those blocks as having the highest wear among blocks with valid records in the same leveling scope and pool, plus the largest wear gap the product tolerates and one save interval. That way, a damaged block's assumed wear is never below its true wear, even if it was the most worn block. The wear-gap limit applies only within one scope and pool, so blocks in other scopes or pools can't serve as the reference. If a whole scope or pool has no valid records, the drive uses a per-product default for it that is never below any block's possible true P/E count. Blocks whose wear is assumed this way are exempt from the bound for each power loss and from the lifetime limit. Only the rule against under-reporting applies to them. In both cases, the drive reports the event to the host, and the wear it reports, such as the NVMe Percentage Used value, includes the assumed values.

## Decisions set per product

This specification deliberately gives no numeric values for these settings. Each product sets the following to match its NAND type and market, in configuration rather than in firmware code:

- The scope of leveling: per plane, per die, or across the whole drive.
- How SLC-mode cycles are counted and weighted, and whether SLC-mode and native blocks form separate pools.
- How large a wear gap is tolerated before relocation starts, when it stops, and when it is forced regardless of load.
- The write and delay budget for background work.
- The wear level above which blocks no longer hold long-lived data, and the policy late in life when most blocks are past it.
- How often wear records are saved, the rated number of unsafe shutdowns, and the lifetime limit on over-count up to that number.
- The default wear value used when a whole leveling scope or pool has no valid wear records. It must never under-report wear.
- When the end-of-life warning is raised.

## Interfaces

- **Garbage collection** carries out the relocations that wear leveling requests. Wear leveling decides which data moves and to which blocks. Garbage collection decides when, provided that it completes each relocation within the deadline that wear leveling sets.
- **Bad-block management** removes retired blocks from wear statistics. End-of-life warnings take spare-block levels into account as well as wear.
- **Read-disturb handling and retention refresh** also move data and erase blocks. Their P/E cycles count toward each block's wear, and the data they move follows the same placement rules.

## Success criteria

The feature is complete when endurance testing passes on standard client and enterprise workloads, as defined in JEDEC JESD219, and on one worst case: a drive mostly full of unchanging data with a small region rewritten constantly. Testing must show that:

- the gap between the most-worn and least-worn blocks, within each leveling scope and pool, stays within product limits throughout;
- the drive reaches its rated endurance, measured as defined in JEDEC JESD218;
- at rated endurance, data written under the placement policy meets the product's data retention requirement;
- wear-leveling overhead stays within its write and delay budgets;
- after each power loss, recovered wear records are never below the true value, and for blocks with valid records, each block's over-count grows by no more than one save interval;
- after the product's rated number of unsafe shutdowns, including power loss during a save, the total over-count of each block with valid records stays within the product's lifetime limit;
- when records are damaged, including when a whole leveling scope or pool has no valid records, no block's assumed wear is below its true wear.

The last three criteria compare wear records with each block's true P/E count. The test setup must record P/E cycles independently of the wear records, for example through a vendor log command or by tracking on the host side. The test plan describes the method.

## Glossary

- **Block:** the smallest unit of NAND that can be erased. It contains many pages.
- **P/E cycle:** one program and one erase of a block. Both programming and erasing wear the cells, and each block survives only a limited number of P/E cycles.
- **Endurance:** how much data a drive can write over its life, usually expressed as terabytes written (TBW) or drive writes per day (DWPD). Endurance depends on write amplification: how many times more data the drive writes to NAND than the host sends.
- **Wear:** the damage a block accumulates through P/E cycles.
- **Wear record:** the stored P/E count of each block.
- **Unsafe shutdown:** a loss of power without a clean shutdown, so that the drive can't save its records first.
- **Over-count:** how far a recovered wear record is above the block's true P/E count.
- **SLC mode:** using a block to store one bit per cell, often as a fast write cache. Blocks wear less per cycle in SLC mode.
- **Garbage collection:** reclaiming blocks that contain mostly stale data.
- **Long-lived data:** data that is written once and rarely changes.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
