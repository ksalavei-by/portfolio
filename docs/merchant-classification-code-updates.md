# Updates to Northbridge merchant classification codes

*Writing sample: Client implementation notice*

| Field | Detail |
|-------|--------|
| Notice ID | NB-MCC-2027-04 |
| Category | Acceptance |
| Published | 15 March 2027 |
| Region | Global |
| Audience | Acquirers, issuers, processors, agents |
| Applies to | Northbridge Network, Northbridge Clearing |
| Effective date | 1 October 2027 |

## Overview

Northbridge is updating its merchant classification code set so it better reflects how merchants operate today. Effective 1 October 2027, Northbridge will update six code descriptions, introduce four new codes, and begin retiring legacy code `D400`, which will be replaced by three more specific codes.

Clients should update their systems, reference data and merchant records to support these changes. Message formats are not changing.

## Key dates

| Date | Milestone |
|------|-----------|
| 15 March 2027 | Updated reference data is available in the Northbridge Client Portal. |
| 1 June 2027 | New and replacement codes are available in the test environment. |
| 1 October 2027 | New codes, replacement codes and updated descriptions take effect. |
| From 15 January 2028 | Monthly `D400` migration reports are sent to acquirers. |
| 31 March 2028, 23:59 UTC | Last date `D400` is accepted in authorization messages. |
| 1 April 2028 | Authorizations carrying `D400` are rejected. |
| 30 April 2028 | Last date clearing records carrying `D400` are accepted. |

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

As a result of these changes:

- Short-term home rentals must no longer be classified under `L100`. Acquirers must use existing code `L140` (Short-Term Home Rentals).
- Digital subscriptions must no longer be classified under `R540`. Acquirers must use the appropriate D-series code listed below.

### New codes

| Code | Description | Includes | Excludes (use instead) |
|------|-------------|----------|------------------------|
| `T155` | Micromobility Rental | Shared e-scooters, e-bikes and bicycles rented by the minute or trip | Ride services with a driver (`T120`) |
| `T170` | Electric Vehicle Charging | Public and semi-public EV charging sessions | Fuel stations offering charging as a secondary service (existing fuel code) |
| `R575` | Peer-to-Peer Resale Marketplaces | Platforms where individuals sell used goods to other individuals | Marketplaces whose sellers are businesses (existing marketplace code) |
| `W200` | Coworking and Flexible Office Space | Hot desks, day passes and short-term private offices | Long-term commercial leases (existing real estate code) |

### Retired code and replacements

Legacy code `D400` (Digital Media and Subscriptions) will be retired and replaced by the following codes.

| Replacement code | Description | Use for |
|------------------|-------------|---------|
| `D410` | Music and Audio Streaming | Music streaming, audiobook and podcast subscriptions |
| `D420` | Video Streaming | Film, TV and live video streaming |
| `D490` | Other Digital Media and Subscriptions | E-books, games, digital publications and any `D400` merchant not covered by `D410` or `D420` |

Fee program and reporting group assignments for `D400` will carry over to `D410`, `D420` and `D490`.

## Transaction processing

Message formats are not changing. Classification codes will continue to be carried in the existing merchant classification field in authorization and clearing messages, with no change to field length or format.

During the transition period (1 October 2027 to 31 March 2028), `D400` and its replacement codes will both be accepted.

From 1 April 2028, authorization messages carrying `D400` will be rejected with response code 58 (Invalid Merchant Classification). Clearing records carrying `D400` will be accepted until 30 April 2028, but only for transactions authorized on or before 31 March 2028.

## Best practices for implementing the code updates

### Acquirers

- Accept `T155`, `T170`, `R575`, `W200`, `D410`, `D420` and `D490` in merchant onboarding and validation processes.
- From 1 October 2027, assign `D410`, `D420` or `D490`, not `D400`, to new and reclassified merchants.
- Migrate all existing `D400` merchants to a replacement code by 31 March 2028. If a merchant is still classified under `D400` after that date, its authorizations will be rejected.
- Review merchants currently classified under `L100` and `R540` against the updated descriptions, and reclassify any merchants that no longer qualify.
- Update code descriptions in merchant portals, statements and internal tools.

### Issuers

- From 1 October 2027, accept the new and replacement codes. Do not reject them or replace them with default values.
- Continue to accept `D400` in authorization messages until 31 March 2028, 23:59 UTC, and in clearing records until 30 April 2028.
- Update code descriptions on cardholder statements, reports and account screens.
- Review all rules that reference `D400`, `R540` or `L100`, including rewards, spend controls, fraud rules and commercial card restrictions. Extend them to the corresponding new codes to avoid unexpected declines or changes to cardholder benefits.

### Processors and third-party platform providers

- Processors that only pass classification codes through, without validating or interpreting them, are not required to make system changes. They should still complete the regression tests described below.
- Processors that validate, store or display classification codes should follow the acquirer and issuer requirements that apply to their services.

## Testing

From 1 June 2027, use the Northbridge test environment to confirm that:

- New and replacement codes are accepted in authorization and clearing messages.
- `D400` is accepted during the transition period.
- `D400` authorizations are rejected with response code 58 in post-retirement test scenarios.
- Updated descriptions display correctly in all customer-facing channels.
- Reports and reconciliation totals balance across legacy and new codes.

After 1 October 2027, monitor for rejected or defaulted classification values and track remaining `D400` volume. Prioritize your highest-volume merchants for migration.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
