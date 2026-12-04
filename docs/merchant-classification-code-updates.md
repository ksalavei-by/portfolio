# Updates to Northbridge merchant classification codes

*Writing sample: Client implementation notice*

| Field | Detail |
|-------|--------|
| Notice ID | NB-MCC-2027-04 |
| Category | Acceptance |
| Published | 15 March 2027 |
| Region | Global |
| Audience | Acquirers, issuers, processors, payment facilitators, agents |
| Applies to | Northbridge Network, Northbridge Clearing |
| Effective date | 1 October 2027, 00:00 UTC |
| Action required | Yes: acquirers, payment facilitators, issuers and processors that validate classification codes |

## Overview

Northbridge is updating its merchant classification code set so it better reflects how merchants operate today. Effective 1 October 2027, Northbridge will update six code descriptions, introduce four new codes, and begin retiring legacy code `D400`, which will be replaced by three more specific codes.

Two of the description changes narrow the scope of existing codes. Some merchants currently classified under `L100` and `R540` must therefore be reclassified.

Message formats are not changing. Clients should update their systems, reference data and merchant records to support these changes.

!!! note "About Northbridge classification codes"
    The codes in this notice are Northbridge merchant classification codes: four-character alphanumeric values used on the Northbridge Network. They are not ISO 18245 merchant category codes.

## What you need to do

| Who | Action | Deadline | Requirement |
|-----|--------|----------|-------------|
| Issuers and processors that validate, store or display classification codes | Accept new and replacement codes in production without rejecting them or replacing them with default values | 1 September 2027 | Mandatory |
| Issuers | Extend rules that reference `D400`, `R540` or `L100` to the corresponding new codes | 1 October 2027 | Recommended |
| Acquirers and payment facilitators | Stop assigning `D400`; use `D410`, `D420` or `D490` for new and reclassified merchants | 1 October 2027 | Mandatory |
| Acquirers and payment facilitators | Migrate all `D400` merchants, and reclassify `L100` and `R540` merchants that no longer qualify | 31 March 2028 | Mandatory |
| All clients | Complete the regression tests in [Testing](#testing) | 31 August 2027 | Recommended |

## Key dates

All dates and times are in UTC. Authorization deadlines apply to the authorization date and time. Clearing deadlines apply to the clearing processing date.

| Date | Milestone |
|------|-----------|
| 15 March 2027 | Notice published. Updated reference data (CSV and JSON) is available in the Northbridge Client Portal. |
| 1 June 2027 | New and replacement codes are available in the test environment. |
| 1 September 2027 | Issuer and processor readiness date. Production systems must accept the new and replacement codes. |
| 1 October 2027, 00:00 | New codes, replacement codes and updated descriptions take effect. Acquirers may begin sending the new codes. `D400` can no longer be assigned to new merchants. |
| From 15 November 2027 | Monthly reports listing merchants still classified under `D400` are sent to acquirers. |
| 31 January 2028 | Recommended milestone: at least 75% of each acquirer's `D400` volume migrated. |
| 31 March 2028, 23:59 | Last date `D400` is accepted in authorization messages. Deadline for reclassifying `L100` and `R540` merchants that no longer qualify. |
| 1 April 2028, 00:00 | Northbridge rejects authorizations carrying `D400`. |
| 30 April 2028, 23:59 | Last date clearing records carrying `D400` are accepted, only for transactions authorized on or before 31 March 2028. |
| 31 March 2029, 23:59 | Last date refunds, reversals and dispute messages that reference an original `D400` transaction are accepted with `D400`. |

## Classification code changes

### Updated descriptions

The following codes keep their current values. Only their descriptions change.

| Code | Current description | New description |
|------|---------------------|-----------------|
| `T120` | Taxicabs and Limousines | Taxis, Limousines and App-Based Ride Services |
| `F310` | Fast Food Restaurants | Quick-Service Restaurants, Including Counter Service and Drive-Through |
| `R540` | Direct Marketing: Continuity and Subscription | Recurring Subscriptions for Physical Goods |
| `L100` | Hotels and Motels | Hotels, Motels and Resorts, Excluding Short-Term Home Rentals |
| `S220` | Computer Programming and Data Processing | Software Development and IT Services |
| `E900` | Schools and Educational Services: Not Elsewhere Classified | Educational Services: Not Elsewhere Classified, Including Online Courses |

The new descriptions for `L100` and `R540` narrow the scope of these codes. By 31 March 2028:

- Short-term home rentals must be reclassified from `L100` to existing code `L140` (Short-Term Home Rentals).
- Digital subscriptions must be reclassified from `R540` to `D410`, `D420` or `D490`. `R540` remains the correct code for recurring subscriptions to physical goods.

Merchants that still match the updated description of their code don't need to be reclassified.

### New codes

| Code | Description | Includes | Excludes (use instead) |
|------|-------------|----------|------------------------|
| `T155` | Micromobility Rental | Shared e-scooters, e-bikes and bicycles rented by the minute or trip | Ride services with a driver (`T120`) |
| `T170` | Electric Vehicle Charging | Public and semi-public EV charging sessions | Fuel stations offering charging as a secondary service (`T310` Service Stations) |
| `R575` | Peer-to-Peer Resale Marketplaces | Platforms where individuals sell used goods to other individuals | Marketplaces whose sellers are businesses (`R570` Online Marketplaces) |
| `W200` | Coworking and Flexible Office Space | Hot desks, day passes and short-term private offices | Long-term commercial leases (`P600` Real Estate Rentals) |

### Retired code and replacements

Legacy code `D400` (Digital Media and Subscriptions) will be retired and replaced by the following codes.

| Replacement code | Description | Use for |
|------------------|-------------|---------|
| `D410` | Music and Audio Streaming | Music streaming, audiobook and podcast subscriptions |
| `D420` | Video Streaming | Film, TV and live video streaming |
| `D490` | Other Digital Media and Subscriptions | E-books, games, digital publications, bundles that span categories, and any `D400` merchant not covered by `D410` or `D420` |

To choose a replacement code:

- Classify each merchant by its primary line of business, which is the category that accounts for the largest share of its card sales volume.
- Use `D490` for merchants that sell bundled subscriptions across categories, such as music and video in one plan, or whose sales have no clearly primary category.
- Payment facilitators and marketplaces must assign a code to each sub-merchant, not only to the platform.

### Fees and reporting

- Fee program and reporting group assignments for `D400` carry over to `D410`, `D420` and `D490`.
- Fee program assignments for `T155`, `T170`, `R575` and `W200` are listed in the Northbridge Fee Schedule, which will be updated on 1 October 2027.
- Merchants reclassified from `L100` or `R540` move to the fee program of their new code. Acquirers should tell affected merchants about any pricing change before reclassifying them.

## What isn't changing

- Message formats, field lengths and field positions
- Fee programs for codes whose descriptions change
- Dispute rights, dispute timeframes and dispute reason codes
- Classification codes not listed in this notice

## Transaction processing

Classification codes continue to be carried in the Merchant Classification Code field: field 18 in authorization messages and field 26 in clearing records. The field stays four characters, alphanumeric.

### Transition period

From 1 October 2027 to 31 March 2028, Northbridge accepts both `D400` and its replacement codes.

### After `D400` is retired

- **Authorizations.** From 1 April 2028, 00:00 UTC, Northbridge rejects authorization requests carrying `D400` at the network, before they reach the issuer. The acquirer receives response code 30 (Format Error) with reject reason `NB114` (Invalid Merchant Classification Code).
- **Clearing.** Clearing records carrying `D400` are accepted until 30 April 2028 only for transactions authorized on or before 31 March 2028. Other clearing records carrying `D400` are rejected with reject reason `NB114`.
- **Refunds, reversals and disputes.** Refunds, reversals, chargebacks, representments and pre-arbitration messages that reference an original `D400` transaction are exempt. They're accepted with `D400` until 31 March 2029.

### Recurring and stored-credential transactions

When a merchant is reclassified, its later recurring and other merchant-initiated transactions carry the new code. A changed classification code on its own isn't a valid reason to decline a merchant-initiated transaction. Acquirers should reclassify subscription merchants between billing cycles and notify them in advance.

## Required actions

### Acquirers and payment facilitators

- Must accept `T155`, `T170`, `R575`, `W200`, `D410`, `D420` and `D490` in merchant onboarding and validation processes.
- From 1 October 2027, must assign `D410`, `D420` or `D490`, not `D400`, to new and reclassified merchants.
- Must migrate all existing `D400` merchants to a replacement code by 31 March 2028. Authorizations from merchants still classified under `D400` after that date will be rejected.
- Must review merchants currently classified under `L100` and `R540` against the updated descriptions, and reclassify those that no longer qualify by 31 March 2028.
- Should prioritize migration by volume, starting with the highest-volume merchants, and use the monthly migration reports to track progress.
- Should update code descriptions in merchant portals, statements and internal tools.

### Issuers

- By 1 September 2027, must accept the new and replacement codes in production. Do not reject them or replace them with default values.
- Must continue to accept `D400` in authorization messages until 31 March 2028, 23:59 UTC, in clearing records until 30 April 2028, and in refunds, reversals and dispute messages until 31 March 2029.
- Should review all rules that reference `D400`, `R540` or `L100`, including rewards, spend controls, fraud rules and commercial card restrictions, and extend them to the corresponding new codes. This prevents unexpected declines and changes to cardholder benefits.
- Should update code descriptions on cardholder statements, reports and account screens.

### Processors and third-party platform providers

- Processors that only pass classification codes through, without validating or interpreting them, are not required to make system changes. They should still complete the regression tests described below.
- Processors that validate, store or display classification codes must follow the acquirer and issuer requirements that apply to their services, including the 1 September 2027 readiness date.
- Gateways, wallets and other providers that keep a local copy of the code table must load the updated reference data before 1 October 2027.

## Testing

From 1 June 2027, use the Northbridge test environment to confirm that:

- New and replacement codes are accepted in authorization and clearing messages.
- `D400` is accepted during the transition period.
- `D400` authorizations are rejected with response code 30 and reject reason `NB114` after retirement.
- Refunds and chargebacks that reference an original `D400` transaction are accepted after retirement.
- Recurring transactions from a reclassified merchant are approved under the new code.
- Updated descriptions display correctly in all customer-facing channels.
- Reports and reconciliation totals balance across legacy and new codes.

To test post-retirement behavior before 1 April 2028, use test acquirer profile `NB-TEST-RETIRE`, which applies the 1 April 2028 rules.

Certification isn't required. Northbridge recommends completing these tests by 31 August 2027.

## After go-live

After 1 October 2027, monitor for rejected or defaulted classification values and track remaining `D400` volume. Acquirers should check their monthly migration reports against the 31 January 2028 milestone.

## Questions

Contact your Northbridge client representative or email mcc-updates@northbridge.example. Include the notice ID NB-MCC-2027-04 in your message.

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 15 March 2027 | Initial publication |

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
