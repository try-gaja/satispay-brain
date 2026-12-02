---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Are the costs of paying, the network and the people the three subjects to be known for?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is #ff3d00 the official Satispay orange, as the site's stylesheet uses it?

### [[01-foundations/04-narrative/uvp.md]]

- [x] Is "People Paying People" the promise, with the value proposition as written?: yes, the gaja team, 2026-11-26

### [[01-foundations/04-narrative/positioning.md]]

- [x] Is "the independent payment network" the primary anchor for all three buyers?: yes, the gaja team, 2026-11-26

### [[01-foundations/03-offer/differentiators.md]]

- [x] Should free acceptance under 10 EUR stay out of the front row, since 26 of 27 promotional POS offers match it?: no, it stays in front with a caveat naming the source, the gaja team, 2026-11-26

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [x] Is "Your offices' lunch map" the first wedge to run?: yes, the gaja team, 2026-11-26

### [[01-foundations/02-audience/README.md]]

- [ ] Are merchants, employers and pagoPA counters the three segments, worked in this order?
- [ ] Does Satispay Welfare sell to companies of 50 to 3,000 employees?
- [ ] Do field sellers work bars, tobacconists and local shops before retail chains?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [x] Should a meal-voucher sticker in the window weigh most in a merchant's score?: yes, the scoring approved by the gaja team, 2026-11-26

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Edenred, Nexi and Bancomat Pay the competitors you meet, with no other to research?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Do employers pay Satispay Welfare as a commission on the face value of the vouchers ordered?
- [ ] Do pharmacies pay for Connect the 0.80 EUR per notice the certifying doctors pay?

### [[01-foundations/01-identity/identity.md]]

- [ ] Is 500,000 merchants, announced with Adyen on 2026-11-24, the figure to use everywhere?
- [ ] Is Satispay Welfare above 45,000 client companies today?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
