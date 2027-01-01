# One-week fax log

Count one ordinary week of faxes, find out which kinds eat the most staff time, and work out what software that reads and sorts them would be worth. The reasoning and the sources are in [How Do You Get Faxes Into the EHR Without Retyping Them?](https://seriousai.partners/how-do-you-get-faxes-into-the-ehr-without-retyping/)

**Hand this to your AI assistant.** Paste this prompt along with the page:

> Walk me through this fax log for one week at my practice. Ask me for one fax type at a time: how many came in, how many minutes each one takes by hand, and how many were exceptions. Then ask me for the minutes to confirm one suggestion, our hourly staff cost with benefits, and the software's yearly cost. If I paste a patient's name, a date of birth or any part of a fax, stop, don't repeat it, and ask me to delete it. Show the math for each line and round only the final dollars. Then use Part 3 to tell me which fax type to automate first, and tell me which of my numbers you're least sure about.

It needs counts and minutes only. Keep patient names, dates of birth and fax images out of it.

## Part 1: the week, by type of fax

The filled rows are a made-up practice. Replace every number with yours.

| Type of fax | A. Faxes in the week | B. Minutes each, by hand | C. Hours by hand (A x B / 60) | D. Exceptions | E. Exception hours (D x B / 60) |
| --- | --- | --- | --- | --- | --- |
| Results and imaging reports (made-up example) | 120 | 3 | 6.0 | 20 | 1.0 |
| Referrals (made-up example) | 40 | 6 | 4.0 | 15 | 1.5 |
| Prior authorization and payer letters (made-up example) | 50 | 6 | 5.0 | 10 | 1.0 |
| Records requests (made-up example) | 30 | 4 | 2.0 | 15 | 1.0 |
| Junk and duplicates (made-up example) | 60 | 1 | 1.0 | 0 | 0.0 |
| **Total (made-up example)** | **300** | | **18.0** | **60** | **4.5** |
| Your type 1 | | | | | |
| Your type 2 | | | | | |
| Your type 3 | | | | | |

- **B. Minutes each, by hand:** time ten faxes of each type from opening to filed, and use the average.
- **D. Exceptions:** faxes where the patient isn't clear, pages are missing, or one packet holds several patients. A person will still work these by hand. If yours take longer than an ordinary fax, time them separately and use that number in column E.

## Part 2: what the change is worth

| Line | Made-up example | Yours |
| --- | --- | --- |
| F. Faxes the software can suggest a patient and type for (total of A minus total of D) | 240 | |
| G. Minutes for a person to confirm one suggestion | 1 | |
| H. Hours to confirm them (F x G / 60) | 4.0 | |
| I. Hours a week after the change (H plus total of E) | 8.5 | |
| J. Hours saved a week (total of C minus I) | 9.5 | |
| K. Average hourly staff cost, wages and benefits | $25 | |
| L. Staff time saved a year (J x K x 52) | $12,350 | |
| M. Software cost a year | $4,800 | |
| N. Net a year (L minus M) | $7,550 | |

This is staff time, so it turns into cash only if you use the hours for something else. If N is zero or below, fix the routing by hand first and count again in six months.

## Part 3: which type to automate first

For each type, hours saved a week = (A minus D) x (B minus G) / 60.

| Type of fax | Hours saved a week | Exceptions as a share of faxes (D / A) |
| --- | --- | --- |
| Results and imaging reports (made-up example) | 3.3 | 17% |
| Referrals (made-up example) | 2.1 | 38% |
| Prior authorization and payer letters (made-up example) | 3.3 | 20% |
| Records requests (made-up example) | 0.8 | 50% |
| Junk and duplicates (made-up example) | 0.0 | 0% |
| Your type | | |

1. Start with the type that saves the most hours. If two are close, take the one with the smaller share of exceptions.
2. If a type saves nothing or less than nothing, leave it as it is. Set its D equal to its A in Part 1, so its full hours stay in the total, and redo Part 2.

## Part 4: test it on faxes you already filed

Before the software touches a live chart, run it on 100 faxes your team filed last month and compare. These are real patient faxes, so sign the business associate agreement with the vendor first.

| Result | Count |
| --- | --- |
| Right patient, right type | |
| Right patient, wrong type | |
| No patient suggested, sent to a person | |
| **Wrong patient suggested** | |

Write down the limits you'll accept before you run the test. Keep the wrong-patient line on its own, since an average hides it. A fax with no suggestion costs a few minutes. A fax in the wrong chart can go unnoticed. A rare error can miss a sample of 100, so keep a person confirming every match after go-live and keep counting.

## Part 5: five questions for the vendor

1. Does it file into our EHR as a labeled document, or does it only send us a PDF?
2. What does it do when it can't tell whose fax it is?
3. Can we require a person to confirm every match, and for how long?
4. How accurate was it at a practice like ours, on patient match and document type separately?
5. Will you sign a business associate agreement before the first fax goes through?

## Sources

- MGMA on digital fax and the one-week fax audit, March 18, 2026: https://www.mgma.com/mgma-stat/fax-isnt-dead-in-healthcare-but-it-can-be-replaced
- Streiffer et al., a fax tool tested in University of Pennsylvania outpatient clinics, JAMIA, October 2024: https://pmc.ncbi.nlm.nih.gov/articles/PMC11413426/

## Limits

This is a planning aid, not legal, billing or compliance advice. The example numbers are invented. Software that reads patient faxes handles protected health information, so check that a signed business associate agreement is in place first.
