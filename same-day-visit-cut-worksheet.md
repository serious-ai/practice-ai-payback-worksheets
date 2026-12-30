# Same-day visit cut worksheet

Estimate what Medicare's 2027 modifier 25 payment cut costs your practice, then check that the first payments applied it correctly. The reasoning and the sources are in [What Does Medicare's 2027 Modifier 25 Cut Mean for My Practice?](https://seriousai.partners/what-does-the-modifier-25-cut-mean-for-my-practice/)

Starting January 1, 2027, when an office visit billed with modifier 25 and a procedure with a 0-day global period land on the same patient and day, Medicare pays the highest-paid service at 100% and the second at 80%. In CMS's examples, a third line is paid at 50%.

## Part 1: estimate the cost

One row per code pair, filled from 12 months of your own Medicare claims.

| Code pair | Pairs in 12 months | Visit rate | Procedure rate | Lower of the two | Cut per pair (20%) | Cost a year |
| --- | --- | --- | --- | --- | --- | --- |
| 99213 + nail debridement (example) | 100 | $93 | $44 | $44 (procedure) | $8.80 | $880 |
| 99213 + subcutaneous debridement (example) | 100 | $93 | $130 | $93 (visit) | $18.60 | $1,860 |
| Your pair | | | | | | |

The example rows use approximate national rates from MGMA's November 11, 2026 article, before the 2027 practice expense changes, and a made-up count of 100 pairs. Replace both with yours.

- **Lower of the two** = the smaller of the visit rate and the procedure rate, at your own locality's 2027 rates.
- **Cut per pair** = lower of the two x 20%.
- **Cost a year** = cut per pair x pairs in 12 months. Add the column up for the practice.

## Which claims go in

- The visit is 99202 to 99205 or 99211 to 99215.
- The procedure has a 0-day global period (indicator 000 in CMS's relative value file). Codes with a 10- or 90-day global period, or a ZZZ indicator, stay out.
- The same practitioner furnished both, or two in the same specialty in the same group practice did.

## Part 2: check the first payments in January

Ask four questions of every cut line. Compare allowed amounts.

1. Does the procedure carry a 0-day global period?
2. Was the highest-paid line paid in full?
3. Was the second line paid at 80% of your local rate, with no second reduction stacked on it?
4. Did the same practitioner, or two in the same specialty in your group, furnish both?

A no on any of them is a line to dispute.

## Sources

- CMS questions and answers on the policy, updated December 10, 2026: https://www.cms.gov/files/document/accounting-e-m-resource-overlap-between-stand-alone-visits-global-periods-modifier-25-updated-12-10.pdf
- CY 2027 Medicare Physician Fee Schedule final rule: https://www.federalregister.gov/documents/2026/11/09/2026-22743/medicare-and-medicaid-programs-cy-2027-payment-policies-under-the-physician-fee-schedule-and-other
- MGMA, Modifier 25 in 2027: https://www.mgma.com/articles/modifier-25-in-2027-billing-office-visits-and-zero-day-procedures

## Limits

This is an estimating aid, not coding, billing, legal or compliance advice. A law signed December 12, 2026 raises most Medicare physician fee schedule payments 2.365% from January 1, 2027, and a second law announced as signed on December 29, 2026 (H.R. 2290, section 205) keeps that increase in place until January 1, 2028, so price your pairs at the rates in effect on the date of service. Confirm coding and contract questions with your compliance lead or counsel.
