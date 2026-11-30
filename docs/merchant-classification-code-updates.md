# Merchant Classification Code Update

*Writing sample: Client implementation notice*

| Field | Detail |
| --- | --- |
| Notice ID | NB-MCC-2027-04 |
| Issued by | Northbridge Payments, Network Operations |
| Published | 15 March 2027 |
| Effective date | 1 October 2027 |
| Transition period ends | 31 March 2028 |
| Audience | Acquirers, issuers, and processors that handle merchant classification data |

## What's changing

On 1 October 2027, the merchant classification code set changes in three ways:

1. **Six existing codes get new descriptions.** The code values stay the same.
2. **Four new codes are added** for business types the current set doesn't cover well, such as EV charging and micromobility rental.
3. **One legacy code is retired** and split into two more specific codes. The legacy code stays valid until 31 March 2028.

Message formats are not changing. Authorization and clearing messages carry classification codes exactly as they do today; only the list of valid values and their descriptions is different.

Appendix A lists every affected code.

## Key dates

| Date | What happens |
| --- | --- |
| 1 October 2027 | New codes, replacement codes, and updated descriptions take effect. Acquirers stop assigning code 5735 to new or reclassified merchants. |
| 1 October 2027 to 31 March 2028 | Transition period. Code 5735 and its two replacements are all valid. |
| 31 March 2028 | Code 5735 is retired. After this date, transactions carrying it may be declined. |

## Does this affect you?

You are probably affected if any of your systems:

- validate classification codes against a fixed list or lookup table
- store, map, or transform classification codes or descriptions
- show codes or descriptions to staff, merchants, or cardholders
- use classification values in reports, dashboards, analytics, or reconciliation

Don't overlook support and operations tools. Agents who look up a merchant's category will see the new descriptions too.

If your systems only pass classification codes through, without validating them or applying business rules, you may not need to change anything. You should still confirm that the new values flow through cleanly and that nothing depends on the legacy code after 31 March 2028.

## What acquirers need to do

- Accept the four new codes in merchant onboarding and boarding validation, and add them wherever staff or merchants choose a code.
- From 1 October 2027, assign one of the two replacement codes, not legacy code 5735, to any new or reclassified merchant.
- Move existing merchants off code 5735 before 31 March 2028. Merchants still on it after that date risk having transactions declined.
- Update the descriptions shown in merchant portals, statements, and internal tools.

## What issuers need to do

- Support the four new codes and both replacement codes from 1 October 2027. Acquirers can start using them on day one, so these values must not be rejected, defaulted to a generic category, or flagged as invalid.
- Keep accepting legacy code 5735 until 31 March 2028.
- Update the descriptions shown on cardholder statements, in reporting, and on account management screens.
- Review any rules tied to code 5735, such as rewards categories, spend controls, or fraud rules, and extend them to the replacement codes where appropriate.

## Before the effective date

Whatever your role, plan to finish the following before 1 October 2027.

**Reference data.** Update validation rules, lookup tables, database constraints, and any other configuration that lists valid codes.

**Downstream systems.** Check that reporting feeds, analytics platforms, reconciliation systems, dashboards, and third-party services can receive the new values. If your processor or platform provider hosts any of these, ask what configuration or deployment steps they need from you.

**Documentation and training.** Update internal documentation, support procedures, onboarding materials, and training content that mention the affected codes or descriptions.

## Testing

Test every system that validates, stores, transforms, displays, or reports classification data. At a minimum, confirm that:

- the four new codes and both replacement codes are accepted
- legacy code 5735 is still accepted during the transition period
- updated descriptions appear correctly everywhere descriptions are shown
- reports and reconciliation produce correct results with the new values
- downstream systems receive and process the values as expected

For pass-through systems with no validation or business logic, an end-to-end check that the new values arrive intact is usually enough.

## After go-live

For the first few weeks after 1 October 2027, watch for rejected or defaulted classification values and confirm that reports and reconciliation look right. Track how many merchants still use code 5735 so you can finish reclassification well before 31 March 2028. Keep implementation and testing records according to your organization's retention procedures.

## Questions

If you aren't sure whether you're affected, contact your processor or platform provider, or email Northbridge Network Operations at mcc-updates@northbridge.example.

This notice is general guidance. It doesn't replace your own technical analysis, testing, or release-readiness process.

## Appendix A: Affected codes

### Updated descriptions

| Code | Current description | New description |
| --- | --- | --- |
| 4121 | Taxicabs and limousines | Taxis, limousines, and app-based ride services |
| 5814 | Fast food restaurants | Quick-service restaurants, including counter service and drive-through |
| 5968 | Direct marketing: continuity and subscription | Recurring subscriptions for physical goods |
| 7011 | Hotels and motels | Hotels, motels, and resorts, excluding short-term home rentals |
| 7372 | Computer programming and data processing | Software development and IT services |
| 8299 | Schools and educational services, not elsewhere classified | Educational services not elsewhere classified, including online courses |

### New codes

| Code | Description |
| --- | --- |
| 4795 | Micromobility rental: shared e-scooters and bikes |
| 5553 | Electric vehicle charging stations |
| 5824 | Peer-to-peer resale marketplaces |
| 7398 | Coworking and flexible office space |

### Retired code and replacements

| Legacy code | Replacement code | Use the replacement for |
| --- | --- | --- |
| 5735 (Digital media and subscriptions) | 5736 | Music and audio streaming subscriptions |
| 5735 (Digital media and subscriptions) | 5737 | Video streaming subscriptions |

---

*This document is an original writing sample. It doesn't describe or disclose any real product, network, or confidential information.*
