---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-25
tags: [revops]
related: []
---
# Account scoring

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://jobs.ashbyhq.com/satispay?departmentId=db6a9203-8b24-49cb-88ee-b4ba94f8a5ce · 05-projects/complete-your-brain/history.md -->

**How well a merchant, an employer or a pagoPA counter fits Satispay, from 0 to 100, read from its address, its shop window, its job ads and its software, with nobody on a call.** [HYPOTHESIS] The weights are our reading of 2026-11-25, built from the public sources of this brain with no closed deal behind them, and they are re-derived once each segment has 30 closed deals, won and lost, an estimate of the count where a row starts to separate.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Milan, Rome, Naples, Turin or Bologna, **10** | another Italian city or town, **5** | outside Italy, **0** |
| 2 | Industry | A: bar, café, bakery, newsstand, tobacconist, local food retail. B: an office-based workforce. C: a pharmacy, **5** | A: other retail, e-commerce. B: a shift workforce. C: a certifying doctor or a condominium administrator, **3** | A: a business paid only by companies. B: a workforce all in a canteen. C: no pagoPA notices at the counter, **0** |
| 3 | Size | A: one to five sites. B: 100 to 1,000 employees. C: an independent pharmacy or a chain, **25** | A: a regional chain. B: 50 to 99, or 1,001 to 3,000 employees. C: a professional office, **13** | A: a national chain with its own payment app. B: under 50 employees. C: /, **0** |
| 4 | Their customers | A: walk-in customers paying under 10 EUR, many times a day. B: employees who eat out at lunch. C: citizens bringing health tickets, **10** | a mix of small and large receipts, or of office and field staff, **5** | receipts mostly above 50 EUR, or a staff that never eats out, **0** |
| 5 | The role that opens the door | A: the owner at the till. B: an HR director or People lead arrived in the last twelve months. C: a Federfarma agreement with Satispay in the province, **10** | A: a store manager. B: an HR lead in post for longer. C: a regional agreement only, **5** | A: a head office far from the shop. B: no HR function. C: no agreement, **0** |
| 6 | The technographic tell | A: a meal-voucher sticker in the window, so voucher customers already come. B: "buoni pasto" or "ticket restaurant" among the benefits of its job ads. C: management software that runs Connect, such as Wingesfar, **20** | A: card POS only. B: "welfare" among the benefits, with no vouchers named. C: other management software, **10** | A: cash only. B: no benefit named. C: no management software, **0** |
| 7 | Momentum | A: a new opening in the last six months. B: headcount up more than 10% in a year. C: a new pharmacy or an acquisition in the last six months, **10** | the same in the last twelve months, **5** | older or none, **0** |
| 8 | Hiring into the function | A: cashiers, baristas or shop staff wanted. B: HR or payroll roles open. C: pharmacists wanted, **10** | one role open, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the address in the business register or on Google Maps |
| Industry | the ATECO code in the chamber of commerce record, or the Google Maps category |
| Size | the sites on Google Maps for a shop or a pharmacy, the LinkedIn headcount for an employer |
| Their customers | the prices on the menu or the site; for an employer, its offices against its plants on LinkedIn |
| The role that opens the door | LinkedIn for the HR director and the date they joined; the Federfarma agreements Satispay announces by province |
| The technographic tell | the shop window in Google Street View or the Google Maps photos; the benefits section of the employer's job ads; the pharmacy's management software in its own job ads or its supplier list |
| Momentum | the opening date on Google Maps and the local press; the LinkedIn headcount trend |
| Hiring into the function | Indeed, InfoJobs and LinkedIn job ads |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
