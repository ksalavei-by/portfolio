# Northbridge technical implementation guide: Merchant category code updates

*Writing sample: client notice*

- *Audience: Acquirers, issuers, processors, and payment facilitators*
- *Purpose: Show how to document a network-wide change for acquirers, issuers, and processors*
- *Skills: Technical implementation writing and information design*

*Northbridge is a fictional card network. This article follows the general structure of card-network technical implementation guides and doesn't describe any real network, product, or rule. Code values are illustrative and don't correspond to ISO 18245 assignments.*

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

Streaming, micromobility, electric vehicle (EV) charging, and peer-to-peer resale have grown into large categories that current MCCs group together or misclassify. Issuers rely on
