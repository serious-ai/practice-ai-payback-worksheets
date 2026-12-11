# BAA review checklist

What to check in a business associate agreement (BAA) before an AI vendor touches your practice's patient data, whichever side drafted it. The reasoning and the sources are in [Should My AI Vendor Sign My BAA or Theirs?](https://seriousai.partners/should-my-ai-vendor-sign-my-baa-or-theirs/)

A BAA is the contract HIPAA requires between a medical practice (a covered entity) and an outside company that handles its patient data (a business associate). HHS calls it a business associate contract, and AWS calls its version a Business Associate Addendum.

## 1. Whose form

| The vendor | Whose BAA | What to check first |
| --- | --- | --- |
| A large platform (Microsoft, AWS, OpenAI, Anthropic) | Expect to sign its standard BAA. Microsoft says it can't use a customer's BAA. | Which of its products the BAA covers, and which settings you have to turn on |
| A smaller AI vendor or implementation firm | Either form, yours or theirs | Every term in section 2, read by your attorney |
| A vendor that won't sign any BAA | None | Keep patient data out of it. Zapier, for one, says it can't sign BAAs for handling PHI. |
| A vendor that only ever receives de-identified data | Ask your attorney | Which HIPAA method did the de-identifying (Expert Determination or Safe Harbor) |

## 2. The terms

The first ten are the terms HHS lists for every business associate contract (45 CFR 164.504(e)). The last row is one HHS's own sample says the parties should spell out.

| # | Term | What HIPAA requires | What to look for |
| --- | --- | --- | --- |
| 1 | Permitted uses | Set out the permitted and required uses and disclosures of patient data | A specific list of purposes, or a tie to the service agreement |
| 2 | No other use | The vendor won't use or disclose the data beyond the contract or the law | Product improvement or model training listed as a permitted use |
| 3 | Safeguards | Appropriate safeguards, including the HIPAA Security Rule for electronic data | Which products and settings the BAA covers |
| 4 | Reporting | Report any use or disclosure the contract doesn't allow, breaches included | A reporting deadline shorter than the rule's 60 calendar days, and who notifies patients and HHS |
| 5 | Patient requests | Help you answer patients' requests for copies, amendments and accountings | A deadline for getting the information back to you |
| 6 | Your duties | Follow the rules that apply to any duty of yours the vendor carries out | Which of your duties, if any, the vendor takes on |
| 7 | Records to HHS | Make its practices, books and records available to HHS | Present as written |
| 8 | End of contract | Return or destroy the data at termination, if feasible | How copies in backups and logs are handled, with written confirmation |
| 9 | Subcontractors | Its subcontractors agree to the same restrictions and conditions | A named list: the cloud host, the AI model provider, any transcription service |
| 10 | Termination | You can end the contract if the vendor violates a material term | Present as written |
| 11 | De-identification | Not one of the ten. HHS's sample says the parties should specify whether the vendor may de-identify the data | What the vendor may do with de-identified data, model training included |

## 3. Questions to send the vendor

- [ ] Which BAA covers the exact product we'll use, and can we see it before we send any data?
- [ ] Which companies does our data pass through on your side, and does each have a BAA with you?
- [ ] Who on your team can see our data, and how long do you keep it?
- [ ] Is our data, or a de-identified copy of it, ever used to train or improve an AI model?
- [ ] How many days after you discover a breach will you tell us, and who notifies patients?
- [ ] At the end of the contract, how do you return or destroy our data, backups included?

## 4. Before it's signed

- [ ] Send de-identified data or none.
- [ ] Keep the signed copy where the practice manager and your attorney can both find it.

## Sources

- HHS, Sample Business Associate Agreement Provisions (published January 25, 2013): https://www.hhs.gov/hipaa/for-professionals/covered-entities/sample-business-associate-agreement-provisions/index.html
- 45 CFR 164.504(e), business associate contracts: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.504
- 45 CFR 164.410, breach notification by a business associate: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.410
- HHS, de-identification guidance: https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html
- Microsoft, HIPAA and the HITECH Act: https://learn.microsoft.com/en-us/compliance/regulatory/offering-hipaa-hitech
- Zapier, data privacy FAQ: https://zapier.com/legal/data-privacy

## Limits

This is a reading aid, not legal or compliance advice. HIPAA and contract questions stop at the framework here: confirm the specifics with your attorney. Vendor positions change, so check each vendor's own page on the day you sign.
