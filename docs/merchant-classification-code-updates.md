# Merchant category code updates

*Writing sample: Technical implementation guide*

- *Audience: Acquirers, issuers, processors, and payment facilitators*
- *Purpose: Show how to document a network-wide change for several client types*
- *Skills: Technical implementation writing and information design*

*Northbridge is a fictional card network. This article follows the general structure of card-network technical implementation guides and doesn't describe any real network, product, or rule. Code values are illustrative. Some may match real ISO 18245 codes with different meanings.*

| Field | Detail |
|-------|--------|
| Release | October 2027 |
| Article | 4.2 |
| Effective date | 1 October 2027 |
| Applies to | Acquirers, issuers, processors, payment facilitators |
| Regions | All |

## Impact summary

| Client type | Requirement | Authorization System | Clearing Platform | Dispute Resolution | Testing |
|-------------|-------------|----------------------|-------------------|--------------------|---------|
| Acquirers | Mandatory | Yes | Yes | Yes | Recommended |
| Payment facilitators | Mandatory | Yes | Yes | Yes | Recommended |
| Issuers | Mandatory | Yes | Yes | Yes | Recommended |
| Processors that validate, store, or display merchant category codes (MCCs) | Mandatory | Yes | Yes | Yes | Recommended |
| Pass-through processors | Optional | No change | No change | No change | Recommended |
| Gateways, wallets, and other providers with local MCC tables | Mandatory | Reference data; stored MCCs for refunds | No | No | Optional |

Message formats, data element lengths, and data element positions don't change. Certification isn't required.

## Article overview

Effective 1 October 2027, Northbridge will add four MCCs, replace MCC 5400 with three new codes, narrow the descriptions of MCCs 7100 and 5540, and update the descriptions of four other MCCs. Issuers and processors that validate, store, or display MCCs must accept the new codes in production by 1 September 2027. Acquirers and payment facilitators must reclassify affected merchants, including merchants that fit the new MCCs, by 31 March 2028.

From 1 April 2028, Northbridge will reject authorization requests that carry MCC 5400. Reversals, refunds, and messages for earlier transactions are exempt, as described in [Processing rules](#processing-rules).

### Background

Streaming, micromobility, electric vehicle (EV) charging, and peer-to-peer resale have grown into large categories that current MCCs group together or misclassify. Issuers rely on MCCs for rewards, spend controls, fraud rules, and commercial card reporting, so these merchants need distinct codes.

## Key dates

All dates are in Coordinated Universal Time (UTC). A milestone that starts on a date applies from 00:00 on that date. A deadline applies through 23:59 on that date.

| Date | Milestone |
|------|-----------|
| 15 March 2027 | Article published; updated MCC reference tables available |
| 1 June 2027 | New MCCs and the `NB-TEST-RETIRE` profile available in the client test environment |
| 1 July 2027 | Fee programs for the new MCCs published in the Northbridge Fee Schedule |
| 31 August 2027 | Recommended completion of regression testing |
| 1 September 2027 | Deadline for issuers and processors to accept new MCCs in production |
| 1 October 2027 | New MCCs effective; acquirers stop assigning MCC 5400 |
| 15 November 2027 | Monthly MCC 5400 migration reports begin |
| 31 January 2028 | Recommended: 75% of each acquirer's MCC 5400 volume migrated, compared with its September 2027 volume |
| 31 March 2028 | Last day MCC 5400 is accepted in authorization requests; reclassification deadline for MCCs 5400, 7100, and 5540, and for merchants that fit the new MCCs |
| 1 April 2028 | Authorization requests and advices with MCC 5400 rejected, with the exceptions in [Processing rules](#processing-rules) |
| 30 April 2028 | Last day to submit clearing records with MCC 5400 for transactions authorized on or before 31 March 2028 |

## Details

### New MCCs

| MCC | Description | Excludes |
|-----|-------------|----------|
| 4155 | Micromobility rental: shared e-scooters, e-bikes, and bicycles | Chauffeured rides (MCC 4120) |
| 4170 | Electric vehicle charging: public and semi-public charging sessions | Fuel stations where charging is secondary (MCC 4310); sites that bill parking and charging as one fee (MCC 7520) |
| 5575 | Peer-to-peer resale marketplaces: individuals selling to individuals | Marketplaces with business sellers (MCC 5570) |
| 7200 | Coworking and flexible office space: hot desks, day passes, and short-term private offices | Long-term commercial leases (MCC 6600) |

A charging site that bills charging as a separate transaction from parking uses MCC 4170 for the charging transaction.

### Retired MCC and replacements

| Retired MCC | Replacement MCC | Use for |
|-------------|-----------------|---------|
| 5400 Digital media and subscriptions | 5410 Music and audio streaming | Music, podcast, and audiobook streaming |
| 5400 Digital media and subscriptions | 5420 Video streaming | On-demand and live video streaming |
| 5400 Digital media and subscriptions | 5490 Other digital media | E-books, games, digital publications, cross-category bundles, and any MCC 5400 merchant not covered by 5410 or 5420 |

### Narrowed descriptions

| MCC | Current description | New description | Merchants that no longer qualify move to |
|-----|---------------------|-----------------|------------------------------------------|
| 7100 | Hotels and motels | Hotels and motels (excludes short-term home rentals) | 7140 Short-term home rentals (existing MCC) |
| 5540 | Direct marketing: continuity and subscription | Direct marketing: recurring subscriptions for physical goods | The MCC for their primary line of business, such as 5410, 5420, or 5490 for digital media, or 7220 for software and online services |

### Updated descriptions (no reclassification required)

| MCC | Current description | New description |
|-----|---------------------|-----------------|
| 4120 | Taxicabs and limousines | Taxis, limousines, and app-based ride services |
| 5310 | Fast food restaurants | Quick-service restaurants, including counter service and drive-through |
| 7220 | Computer programming and data processing | Software development and IT services |
| 8900 | Schools and educational services, not elsewhere classified | Schools and educational services, not elsewhere classified, including online courses |

Merchants on other MCCs that now fit an updated description may move to it, but don't have to.

## Technical specifications

### Data elements

A data element (DE) is a numbered field in an authorization or clearing message.

| Data element | Name | Format | Messages | Change |
|--------------|------|--------|----------|--------|
| DE 18 | Merchant Type | n 4 | Authorization request, advice, and reversal | New values 4155, 4170, 5410, 5420, 5490, 5575, and 7200; value 5400 rejected from 1 April 2028, except as described in [Processing rules](#processing-rules) |
| DE 18 | Merchant Type | n 4 | Clearing record | Same new values; value 5400 accepted through 30 April 2028 for transactions authorized on or before 31 March 2028, and on refunds, reversals, and dispute messages as described in [Processing rules](#processing-rules) |
| DE 13 | Local Transaction Date | n 4 | Advice | No format change; the Authorization System uses it to decide whether an advice is exempt from the MCC 5400 rejection |
| DE 90 | Original Data Elements | n 42 | Authorization reversal and refund authorization | No format change; now required on refund authorizations that relate to an original transaction, so the Authorization System can link them for the MCC 5400 exemption |
| DE 39 | Response Code | an 2 | Authorization response | Value 30 returned when the Authorization System rejects DE 18 |
| DE 44 | Additional Response Data | ans ..25 | Authorization response | Existing reject layout, now also used for MCC rejects: positions 1 to 4 carry reject code 0114, and positions 5 to 7 carry 018, which identifies DE 18 as the data element in error |

### Reject codes

| Code | Description | Returned by | Condition |
|------|-------------|-------------|-----------|
| 0114 | Invalid or retired MCC | Authorization System | DE 18 = 5400 on or after 1 April 2028, except on reversals, refund authorizations, and advices described in [Processing rules](#processing-rules) |
| 0114 | Invalid or retired MCC | Authorization System | DE 18 contains 4155, 4170, 5410, 5420, 5490, 5575, or 7200 before 1 October 2027 |
| 0114 | Invalid or retired MCC | Clearing Platform | DE 18 = 5400 in a clearing record submitted after 30 April 2028, or for a transaction authorized after 31 March 2028, except on refunds, reversals, and dispute messages |

In authorization responses, the Authorization System returns DE 39 = 30, and DE 44 carries reject code 0114 and the data element in error. In clearing, reject code 0114 appears in the reject record.

### Processing rules

- **Authorization:** From 1 April 2028 at 00:00 UTC, the Authorization System rejects requests and advices with MCC 5400 before they reach the issuer. These messages are exempt:
    - Reversals and refund authorizations that reference an original MCC 5400 transaction in DE 90 (Original Data Elements).
    - Advices for transactions approved on or before 31 March 2028, based on the local transaction date in DE 13 (Local Transaction Date). Like offline transactions, this uses a local date, not UTC.
- **Refunds with no original transaction:** A refund authorization that doesn't reference an original transaction in DE 90 must carry the merchant's current MCC.
- **New MCCs before the effective date:** Before 1 October 2027, the Authorization System rejects production authorizations that carry a new MCC.
- **Transaction date:** "Authorized on or before 31 March 2028" is based on the Authorization System's UTC timestamp. For clearing records with no authorization, such as offline or below-floor-limit transactions, the local transaction date in the clearing record applies. This and the advice rule above are the only exceptions to the UTC rule in [Key dates](#key-dates).
- **MCC in clearing:** A clearing record carries the MCC from its authorization, even if the merchant was reclassified in between. Northbridge doesn't treat that difference as an authorization-to-clearing mismatch.
- **Late presentments:** Exception to the clearing MCC rule: clearing records for MCC 5400 transactions that are submitted after 30 April 2028, such as delayed charges, must carry the merchant's new MCC.
- **Refunds, reversals, and disputes:** These messages must carry the MCC of the original transaction. MCC 5400 is accepted on them with no end date when the original transaction used it. For this reason, MCC 5400 stays in Northbridge reference tables permanently, marked as retired.
- **Merchant-initiated transactions:** Issuers must not decline a recurring, installment, or other merchant-initiated transaction only because its MCC differs from the MCC on the original transaction.
- **Stand-in processing:** Stand-in parameters that refer to MCC 5400 apply to MCCs 5410, 5420, and 5490 from 1 October 2027 unless the issuer updates them.

## Client requirements

### Acquirers and payment facilitators

- Load the updated MCC reference tables into onboarding and validation systems before 1 October 2027.
- Don't send the new MCCs in production before 1 October 2027.
- From 1 October 2027, assign MCC 5410, 5420, or 5490 to new and reclassified merchants. Don't assign MCC 5400.
- Reclassify all MCC 5400 merchants by 31 March 2028, starting with the highest-volume merchants.
- Move merchants that fit MCC 4155, 4170, 5575, or 7200 to the new MCC by 31 March 2028.
- Review MCC 7100 and 5540 merchants against the narrowed descriptions, and reclassify those that no longer qualify by 31 March 2028.
- Classify each merchant by its primary line of business: the category with the largest share of its card sales volume, or of its expected volume for a new merchant. For merchants moving from MCC 5400 or 5540 that sell cross-category digital bundles or have no clear primary category, use MCC 5490.
- Assign an MCC to each sponsored merchant of a payment facilitator.
- Store the MCC of each transaction, so that refunds, reversals, and dispute messages can carry the original MCC.
- Fill in DE 90 on reversals, and on refund authorizations that relate to an original transaction. DE 90 is now required on these refunds, because without it, a refund with MCC 5400 is rejected.
- Keep MCC 5400 in your onboarding and validation tables, marked as retired, so that refunds, reversals, and dispute messages for MCC 5400 transactions keep working. Don't delete it.
- Notify affected merchants of any pricing change at least 30 days before reclassifying them.
- Map DE 39 = 30 with reject code 0114 to a clear message for merchants, such as "Merchant category code no longer valid. Contact your acquirer." DE 39 = 30 also covers other format errors.

### Issuers

- Accept the new MCCs in production by 1 September 2027. Don't reject them or replace them with default values.
- Continue to accept MCC 5400 in authorizations through 31 March 2028, in clearing through 30 April 2028, and on refunds, reversals, and dispute messages as described in [Processing rules](#processing-rules).
- Review rewards, spend-control, fraud, stand-in, and commercial card rules that refer to MCCs 5400, 5540, or 7100, and extend them to the new codes where appropriate. Only stand-in parameters carry over automatically. Other rules, such as commercial card block lists that refer to MCC 5400, don't apply to MCCs 5410, 5420, or 5490 until you update them.
- Update MCC descriptions on cardholder statements and account screens.
- Keep MCC 5400 in your MCC tables, marked as retired, so that refunds, reversals, and dispute messages for MCC 5400 transactions keep working. Don't delete it.

### Processors and other providers

- Processors that only pass MCCs through need no system changes but should complete regression testing.
- Processors that validate, store, or display MCCs must meet the acquirer and issuer requirements for the services they provide, including the 1 September 2027 readiness date.
- Gateways, wallets, and other parties that keep a local MCC table must load the updated tables before 1 October 2027.
- Gateways that initiate refunds must store the MCC of each transaction, so that refunds carry the original MCC.
- Processors, gateways, and other parties that keep a local MCC table must keep MCC 5400 in it, marked as retired. Don't delete it.

## Testing

Certification isn't required. Northbridge recommends completing regression testing in the client test environment by 31 August 2027. New MCCs are available there from 1 June 2027.

To test behavior after MCC 5400 is retired, use test environment profile `NB-TEST-RETIRE`. It's available from 1 June 2027 through 31 March 2028.

| Scenario | Profile | Expected result |
|----------|---------|-----------------|
| Authorization with MCC 4155, 4170, 5410, 5420, 5490, 5575, or 7200 | Standard | Approved or declined by issuer as normal |
| Clearing record with a new MCC | Standard | Accepted and delivered to the issuer |
| Authorization with MCC 5400 | Standard | Forwarded to issuer |
| Authorization with MCC 5400 | `NB-TEST-RETIRE` | Rejected: DE 39 = 30, DE 44 = 0114018 |
| Reversal or refund authorization that references an original MCC 5400 transaction | `NB-TEST-RETIRE` | Accepted |
| Advice with MCC 5400 for a transaction approved before the cutoff | `NB-TEST-RETIRE` | Accepted |
| Refund authorization with MCC 5400 and no DE 90 | `NB-TEST-RETIRE` | Rejected: DE 39 = 30, DE 44 = 0114018 |
| Refund authorization with no DE 90 that carries the merchant's current MCC | `NB-TEST-RETIRE` | Accepted |
| Clearing record with MCC 5400, authorized before the cutoff | `NB-TEST-RETIRE` | Accepted |
| Clearing record with MCC 5400, authorized after the cutoff | `NB-TEST-RETIRE` | Rejected with reject code 0114 |
| Clearing record with MCC 5400, submitted after 30 April 2028 | `NB-TEST-RETIRE` | Rejected with reject code 0114; accepted when resubmitted with the merchant's new MCC |
| Clearing record whose MCC differs from its authorization because the merchant was reclassified | Standard | Accepted; not flagged as a mismatch |
| Refund or chargeback that references an original MCC 5400 transaction | `NB-TEST-RETIRE` | Accepted |
| Authorization with MCC 5410, 5420, or 5490 processed in stand-in | Standard | Stand-in parameters for MCC 5400 applied, unless the issuer has updated them |
| Recurring transaction with a new MCC after reclassification | Standard | Not declined because of the MCC change |

## Fees and compliance

- Fee program and reporting group assignments for MCC 5400 carry over to MCCs 5410, 5420, and 5490.
- Merchants moved from MCC 5540 or 7100 take the fee program of their new MCC.
- Fee programs for MCCs 4155, 4170, 5575, and 7200 will be published in the Northbridge Fee Schedule on 1 July 2027, effective 1 October 2027.
- MCCs with updated descriptions keep their current fee programs.
- From 15 November 2027, acquirers receive monthly reports that list their merchants still on MCC 5400 and their progress toward the 75% target.
- Reclassifications from MCCs 7100 and 5540, and moves to MCCs 4155, 4170, 5575, and 7200, aren't tracked in these reports. Northbridge checks them through its regular MCC review process.

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
