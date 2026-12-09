# Payer takeback checklist

What to watch on your payment files after a payer stops requiring prior authorization for a service. The reasoning and the sources are in [Can a Payer Deny or Recoup a Claim After Dropping Prior Authorization?](https://seriousai.partners/can-a-payer-deny-a-claim-after-removing-prior-authorization/)

The 835 (also called the ERA or electronic remittance advice) is the electronic payment file a payer sends back with each payment. A takeback is money the payer recovers after it paid you. Payers also call it an overpayment recovery or a recoupment.

## 1. The signals

| Signal | Where it shows | What it tells you | What to do |
| --- | --- | --- | --- |
| Records request | A letter, the payer portal, or reason code 252 on the claim | The payer wants documentation before it decides | Send what was asked for by the date given, and log it |
| Medical necessity denial | Reason code 50 on the claim or line | The payer says the service wasn't medically necessary | Pull the note and the payer's medical policy, then decide on an appeal |
| Missing authorization denial | Reason code 197 on the claim or line | The payer says an authorization was absent | Check the date of service and plan against the payer's removal notice |
| Reversal | Claim status 22 | An earlier payment is being undone | Match it to the original claim and look for a corrected claim |
| Refund letter | Mail or the payer portal | The payer says it overpaid you | Log the date, the reason and the dispute deadline that day |
| Overpayment recovery | WO in the PLB segment, as a positive amount | Money is coming out of this payment | Match the reference ID to a claim and a letter |
| Balance forward | FB in the PLB segment | A balance is moving between payment files | Follow it to the next file until it clears |

PLB is the provider-level adjustment segment near the end of the 835. It can hold takebacks that don't appear on any claim line in the same file, so a report built only from claim lines can miss them. Payers use these codes differently, so check each payer's own 835 guide.

## 2. Before the visit

- [ ] Save the payer's removal notice, with the plans, codes and effective date it covers.
- [ ] Check the requirement for this patient's plan in the payer's own tool, and keep a dated copy of the answer.
- [ ] Ask whether the payer offers a voluntary review before the service for this plan, and what a favorable answer protects.
- [ ] Put the payer's medical policy for the service where the clinician and the biller can both find it.

## 3. The takeback log

One row for each letter, reversal or recovery.

| Column | What goes in it |
| --- | --- |
| Payer and plan | The plan type matters, since rules differ for Medicare Advantage, commercial and Medicaid plans |
| Claim number and date of service | From the original 835 |
| Code billed | The CPT or HCPCS code |
| Authorization on the date of service | Required and approved, or not required (with the dated copy from section 2) |
| Date of letter or 835 | Whichever came first |
| Reason given | The payer's words, plus the reason code |
| Dispute deadline | From the letter, the provider manual or the contract |
| Amount asked for | Dollars |
| Amount taken, and the PLB reference ID | From the 835 |
| Outcome | Paid back, disputed, overturned, upheld |

Keep patient details in your own systems. Use a claim number here, not a name.

## 4. Once a month, by payer

- [ ] Medical necessity denials (reason code 50) per 100 claims, for the codes that came off the authorization list. Compare the same codes before and after the change.
- [ ] Records requests for those codes.
- [ ] Takeback dollars per $1,000 paid.
- [ ] Every log row with a dispute deadline in the next 30 days, with one named person on each.

## 5. Questions for counsel or your contracting lead

- How far back can this payer reach under our contract and our state's law?
- Can it take money out of future payments while a dispute is open?
- What does an approval protect, and what protects a service that needed none?

A working aid, not legal, billing or compliance advice.
