# Merchant category code updates

*Writing sample: Technical implementation guide*

*Northbridge is a fictional card network. This article follows the general structure of card-network technical implementation guides and doesn't describe any real network, product, or rule. Code values are illustrative and don't correspond to ISO 18245 assignments.*

- *Audience: Acquirers, issuers, processors, and payment facilitators*
- *Purpose: Show how to document a network-wide change for several client types*
- *Skills: Technical implementation writing and information design*

| Field | Detail |
|-------|--------|
| Release | October 2027 Business Enhancements |
| Article | 4.2 |
| Effective date | 1 October 2027 |
| Applies to | Acquirers, issuers, processors, payment facilitators |
| Regions | All |

- *Audience: Acquirers, issuers, processors, and payment facilitators*
- *Purpose: Show how to document a network-wide change for several client types*
- *Skills: Technical implementation writing and information design*

| Field | Detail |
|-------|--------|
| Release | October 2027 Business Enhancements |
| Article | 4.2 |
| Effective date | 1 October 2027 |
| Applies to | Acquirers, issuers, processors, payment facilitators |
| Regions | All |

## Impact summary

| Client type | Requirement | Authorization System | Clearing Platform | Dispute Resolution | Testing |
|-------------|-------------|----------------------|-------------------|--------------------|---------|
| Acquirers | Mandatory | Yes | Yes | Yes | Recommended |
| Payment facilitators | Mandatory | Yes | Yes | No | Recommended |
| Issuers | Mandatory | Yes | Yes | Yes | Recommended |
| Processors that validate, store, or display merchant category codes (MCCs) | Mandatory | Yes | Yes | Yes | Recommended |
| Pass-through processors | Optional | No change | No change | No change | Recommended |
| Gateways, wallets, and other providers with local MCC tables | Mandatory | Reference data only | No | No | Optional |

Message formats, data element lengths, and data element positions don't change. Certification isn't required.

## Article overview

Effective 1 October 2027, Northbridge will add four MCCs, replace MCC 5400 with three new codes, and narrow the descriptions of MCCs 7100 and 5540. Issuers and processors that validate, store, or display MCCs must accept the new codes in production by 1 September 2027. Acquirers and payment facilitators must reclassify affected merchants by 31 March 2028.

From 1 April 2028, Northbridge will reject authorization requests that carry MCC 5400.

### Background

Streaming, micromobility, electric vehicle (EV) charging, and peer-to-peer resale have grown into large categories that current MCCs group together or misclassify. Issuers rely on MCCs for rewards, spend controls, fraud rules, and commercial card reporting, so these merchants need distinct codes.

## Key dates

All dates are in Coordinated Universal Time (UTC). A milestone that starts on a date applies from 00:00 on that date. A deadline applies through 23:59 on that date.

| Date | Milestone |
|------|-----------|
| 15 March 2027 | Article published; updated MCC reference tables available |
| 1 June 2027 | New MCCs available in the client test environment |
| 31 August 2027 | Recommended completion of regression testing |
| 1 September 2027 | Deadline for issuers and processors to accept new MCCs in production |
| 1 October 2027 | New MCCs effective; acquirers stop assigning MCC 5400 |
| 15 November 2027 | Monthly MCC 5400 migration reports begin |
| 31 January 2028 | Recommended: 75% of each acquirer's MCC 5400 volume migrated |
| 31 March 2028 | Last day MCC 5400 is accepted in authorizations; reclassification deadline for MCCs 5400, 7100, and 5540 |
| 1 April 2028 | Authorizations with MCC 5400 rejected |
| 30 April 2028 | Last day to submit clearing records with MCC 5400 for transactions authorized on or before 31 March 2028 |

## Details

### New MCCs

| MCC | Description | Excludes |
|-----|-------------|----------|
| 4155 | Micromobility rental: shared e-scooters, e-bikes, and bicycles | Chauffeured rides (MCC 4120) |
| 4170 | Electric vehicle charging: public and semi-public charging sessions | Fuel stations where charging is secondary (MCC 4310); sites that bill parking and charging as one fee (MCC 7520) |
| 5575 | Peer-to-peer resale marketplaces: individuals selling to individuals | Marketplaces with business sellers (MCC 5570) |
| 7200 | Coworking and flexible office space: hot desks, day passes, and short-term private offices | Long-term commercial leases (MCC 6600) |

A charging site that bills parking and charging as separate line items uses MCC 4170 for the charging transaction.

### Retired MCC and replacements

| Retired MCC | Replacement MCC | Use for |
|-------------|-----------------|---------|
| 5400 Digital media and subscriptions | 5410 Music and audio streaming | Music, podcast, and audiobook streaming |
| 5400 Digital media and subscriptions | 5420 Video streaming | On-demand and live video streaming |
| 5400 Digital media and subscriptions | 5490 Other digital media | E-books, games, digital publications, cross-category bundles, and any MCC 5400 merchant not covered by 5410 or 5420 |

### Narrowed descriptions

| MCC | Current description | New description | Merchants that no longer qualify move to |
|-----|---------------------|-----------------|------------------------------------------|
| 7100 | Hotels and motels | Hotels, motels, and resorts (excludes short-term home rentals) | 7140 Short-term home rentals (existing MCC) |
| 5540 | Direct marketing: continuity and subscription | Direct marketing: recurring subscriptions for physical goods | 5410, 5420, or 5490 |

### Updated descriptions (no reclassification required)

| MCC | Current description | New description |
|-----|---------------------|-----------------|
| 4120 | Taxicabs and limousines | Taxis, limousines, and app-based ride services |
| 5310 | Fast food restaurants | Quick-service restaurants, including counter service and drive-through |
| 7220 | Computer programming and data processing | Software development and IT services |
| 8900 | Schools and educational services, not elsewhere classified | Schools and educational services, not elsewhere classified, including online courses |

## Technical specifications

### Data elements

A data element (DE) is a numbered field in an authorization or clearing message.

| Data element | Name | Format | Messages | Change |
|--------------|------|--------|----------|--------|
| DE 18 | Merchant Type | n 4 | Authorization request and advice | New values 4155, 4170, 5410, 5420, 5490, 5575, and 7200; value 5400 rejected from 1 April 2028 |
| DE 26 | Card Acceptor Business Code | n 4 | Clearing record | Same new values; value 5400 accepted through 30 April 2028 for transactions authorized on or before 31 March 2028, and on refunds, reversals, and dispute messages as described in [Processing rules](#processing-rules) |
| DE 39 | Response Code | an 2 | Authorization response | Value 30 returned when DE 18 contains a retired MCC |
| DE 44 | Additional Response Data | ans ..25 | Authorization response | Value 018 identifies DE 18 as the data element in error |

### Reject codes

| Code | Description | Returned by | Condition |
|------|-------------|-------------|-----------|
| 0114 | Invalid or retired MCC | Authorization System | DE 18 = 5400 on or after 1 April 2028 |
| 0114 | Invalid or retired MCC | Clearing Platform | DE 26 = 5400 after 30 April 2028, or for a transaction authorized after 31 March 2028, except on refunds, reversals, and dispute messages |

The Authorization System also returns DE 39 = 30 and DE 44 = 018 with reject code 0114.

### Processing rules

- **Authorization:** From 1 April 2028 at 00:00 UTC, the Authorization System rejects requests with MCC 5400 before they reach the issuer.
- **Merchant-initiated transactions:** Issuers must not decline a recurring, installment, or other merchant-initiated transaction only because its MCC differs from the MCC on the original transaction.
- **Refunds, reversals, and disputes:** These messages must carry the MCC of the original transaction. MCC 5400 is accepted on them for as long as the original transaction remains within Northbridge Dispute Resolution time limits.
- **Stand-in processing:** Stand-in parameters that refer to MCC 5400 apply to MCCs 5410, 5420, and 5490 from 1 October 2027 unless the issuer updates them.

## Client requirements

### Acquirers and payment facilitators

- Load the updated MCC reference tables into onboarding and validation systems before 1 October 2027.
- From 1 October 2027, assign MCC 5410, 5420, or 5490 to new and reclassified merchants. Don't assign MCC 5400.
- Reclassify all MCC 5400 merchants by 31 March 2028, starting with the highest-volume merchants.
- Review MCC 7100 and 5540 merchants against the narrowed descriptions, and reclassify those that no longer qualify by 31 March 2028.
- Classify each merchant by its primary line of business: the category with the largest share of its card sales volume. Use MCC 5490 for cross-category bundles or merchants with no clear primary category.
- Assign an MCC to each sponsored merchant of a payment facilitator or marketplace.
- Notify affected merchants of any pricing change at least 30 days before reclassifying them.

### Issuers

- Accept the new MCCs in production by 1 September 2027. Don't reject them or replace them with default values.
- Continue to accept MCC 5400 in authorizations through 31 March 2028, in clearing through 30 April 2028, and on refunds, reversals, and dispute messages as described in [Processing rules](#processing-rules).
- Review rewards, spend-control, fraud, stand-in, and commercial card rules that refer to MCCs 5400, 5540, or 7100, and extend them to the new codes where appropriate.
- Update MCC descriptions on cardholder statements and account screens.

### Processors and other providers

- Processors that only pass MCCs through need no system changes but should complete regression testing.
- Processors that validate, store, or display MCCs must meet the acquirer and issuer requirements for the services they provide, including the 1 September 2027 readiness date.
- Gateways, wallets, and other parties that keep a local MCC table must load the updated tables before 1 October 2027.

## Testing

Certification isn't required. Northbridge recommends completing regression testing in the client test environment by 31 August 2027. New MCCs are available there from 1 June 2027.

To test behavior after MCC 5400 is retired, use test environment profile `NB-TEST-RETIRE` before 1 April 2028.

| Scenario | Profile | Expected result |
|----------|---------|-----------------|
| Authorization with MCC 4155, 4170, 5410, 5420, 5490, 5575, or 7200 | Standard | Approved or declined by issuer as normal |
| Authorization with MCC 5400 | Standard | Forwarded to issuer |
| Authorization with MCC 5400 | `NB-TEST-RETIRE` | Rejected: DE 39 = 30, DE 44 = 018, reject code 0114 |
| Clearing record with MCC 5400, authorized before cutoff | `NB-TEST-RETIRE` | Accepted |
| Clearing record with MCC 5400, authorized after cutoff | `NB-TEST-RETIRE` | Rejected with reject code 0114 |
| Refund or chargeback referencing an original MCC 5400 transaction | `NB-TEST-RETIRE` | Accepted |
| Recurring transaction with a new MCC after reclassification | Standard | Not declined because of the MCC change |

## Fees and compliance

- Fee program and reporting group assignments for MCC 5400 carry over to MCCs 5410, 5420, and 5490.
- Merchants moved from MCC 5540 or 7100 take the fee program of their new MCC.
- Fee programs for MCCs 4155, 4170, 5575, and 7200 will be published in the Northbridge Fee Schedule effective 1 October 2027.
- MCCs with updated descriptions keep their current fee programs.
- Monthly reports listing merchants still on MCC 5400 will be sent to acquirers from 15 November 2027.
