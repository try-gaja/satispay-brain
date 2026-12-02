---
status: emergent
scope: company
description: "One segment: who they are, their pains, how they buy"
last-reviewed: 2026-11-25
tags: [foundations, audience, icp]
related: []
---
# Segment C: Counters that collect pagoPA (pharmacies first)

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://www.satispay.com/it-it/business/connect/ -->

**Pharmacies, from the independent owner to a chain of 600, and the professional offices where a citizen pays a public notice at the counter: certifying doctors for driving licences, condominium administrators.** Since 2021-03-01 health tickets are paid only through pagoPA, and a pharmacy that collects them keeps a fee of 1 to 2 EUR where the region allows it. In 2026 every pharmacy also had to register its POS against its cash register, so the counter's software and its payment devices are on the owner's desk this year.

## Segment at a glance

<!-- weight: 0.55 | source: https://www.fpress.it/dalle-regioni/a-bologna-pagamenti-pagopa-nelle-farmacie-e-stavolta-federfarma-non-obietta/ -->
| Item | Value |
|---|---|
| Revenue | / |
| Employees | an independent pharmacy with a few pharmacists to a chain of 600 pharmacies |
| Funding | owner-run, financed through the pharmacy bank, Banca Credifarma, or part of a group such as Hippocrates Holding |
| Team it serves | the pharmacists at the counter |
| Typical stack | pharmacy management software, Wingesfar by CompuGroup Medical or Winfarm, a card POS from the bank or Nexi, the telematic cash register |

## Pain points

| Pain | How they say it | What it costs | Deeper truth |
|---|---|---|---|
| The card fee on a ticket that is not theirs | "il farmacista, a fronte della specifica transazione con carta di credito, pagava delle commissioni" | a fee on money collected for the health authority, passed on euro for euro | the pharmacy earns on the ticket only the collection fee the region allows |
| Who keeps the collection fee | the 2 EUR "è da intendersi come un costo per il servizio di pagamento del ticket" (Federfarma Liguria) | 1 to 2 EUR per ticket, suspended in Tuscany in 2023, capped at 1 EUR in Campania | the fee is the pharmacy's only reason to offer the service |
| The POS and the cash register | wrong digits typed from the register to the POS, "digitare un euro invece di dieci" | since 2026 each POS registered against the cash register | the management software is the centre of the counter, and a payment it does not read is a second job |
| Being seen as a shop | a plan to sell postal bills in pharmacies was dropped in 2016 because it "svilisce la farmacia e il farmacista" | / | a pharmacy accepts a payment service when it serves health, not commerce |

## Goals

| Goal | How they measure it |
|---|---|
| Collect the tickets without paying a card fee on them | the fees on the statement against the tickets collected |
| Keep the citizen in the pharmacy for the whole visit | prescriptions and products sold in the same visit |
| A counter that runs on one system | payments read by the management software, no double entry |

## Value proposition

<!-- source: https://www.satispay.com/it-it/business/connect/ -->
**Collect pagoPA notices at your counter from the management software you already run, with no POS, no prepaid fund and a fee set for the pharmacy.** [HYPOTHESIS] It leads here because the pharmacy's question is the cost of the ticket and the software at the counter, and Connect answers both through the provincial Federfarma agreements and the integration in Wingesfar.

## Current alternatives

| Alternative | What it looks like here | What we answer |
|---|---|---|
| Do nothing | the citizen is sent to the bank, the post office, a tobacconist or a Mooney, Lottomatica or Sisal point to pay the notice | the citizen pays in the same visit, and the pharmacy keeps the visit |
| Do it yourself | [HYPOTHESIS] the ticket collected by card on the existing POS, paying the card fee | a fee set for the pharmacy, with no POS |
| Allocate budget | Nexi's pagoPA on the SmartPOS, more than 1,000 pharmacies through Federfarma agreements in Sicily and Molise; Credifarma with Banca Ifis | Connect inside Wingesfar and the Satispay network on the same account |

## Barriers

- **The association decides first.** A pharmacy joins through the agreement its provincial or regional Federfarma signs, and Nexi has signed its own.
- **The region sets the fee.** Whether the pharmacy may charge for collecting a ticket, and how much, is a regional rule that changes.
- **The software house is the gate.** A payment the management software does not read is not adopted at the counter.
- **Connect needs Satispay Business.** The pharmacy opens a merchant account first.

## Buying process

<!-- source: https://www.lanazione.it/prato/cronaca/pagamento-ticket-in-farmacia-6711fc31 | weight: 0.55 -->
| Item | Value |
|---|---|
| Who signs | the pharmacy owner; at a chain the CEO, as Davide Tavaniello for Hippocrates Holding |
| Budget | the owner's own; no fixed fee, a fee per notice |
| Sales cycle | [HYPOTHESIS] days once the province has an agreement and the software runs Connect, read from the Federfarma roll-outs of Piedmont, Romagna and Prato |
| Way in | the provincial Federfarma president, the software house, Banca Credifarma |
| Owner after the signature | the pharmacist at the counter |

## Channels

- **Federfarma agreements by province.** Piedmont, 80% of the region's pharmacies by end 2021; Romagna, 200 pharmacies; Prato, 31.
- **Pharmacy software houses.** CompuGroup Medical runs Connect inside Wingesfar.
- **The pharmacy bank.** Banca Credifarma resells Satispay Business and Connect.
- **Professional associations for other counters.** SIMCE for certifying doctors, at 0.80 EUR a notice; Progetti e Soluzioni and BuildingPay for condominium administrators.
- **Chains, one deal for hundreds of counters.** Hippocrates Holding brought Connect to its 600 pharmacies.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria every segment shares, and the segments side by side
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the exclusions of this segment
- [[01-foundations/02-audience/03-archetypes/buying-committee.md]], who decides inside these accounts
- [[01-foundations/02-audience/03-archetypes/champion.md]], who carries the deal inside
- [[01-foundations/02-audience/03-archetypes/decision-maker.md]], who signs
