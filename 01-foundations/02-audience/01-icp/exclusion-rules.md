---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-25
tags: [foundations, audience, icp]
related: []
---
# Exclusion rules

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://www.satispay.com/it-it/business/ -->

Our reading, from the site, the customers and the prices: Satispay publishes no list of who it declines.

**An account is out when it cannot take a payment from a private person in Italy, or when it would compete with Satispay for the same payment.** [HYPOTHESIS] A shop that passes every row and takes only large receipts by card, a furniture showroom or a car dealer, gains little from free acceptance under 10 EUR and wants a card POS at the lowest card rate instead.

## General exclusions

| Exclusion | Fails when |
|---|---|
| No Italian tax identity | The business has no Italian VAT number or tax code and no fiscal representative in Italy |
| Paid by companies, never by people | Every payment it takes comes from another business: Satispay Business takes payments from private users only |
| A payments competitor | [HYPOTHESIS] The account is an acquirer, a meal-voucher issuer, a bank or a payment app selling the same acceptance or the same vouchers |
| No customers or staff in Italy | [HYPOTHESIS] Its buyers or its employees are outside Italy, where the 6.5 million users and the welfare network are not |

## Merchants on small receipts exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Large receipts only | [HYPOTHESIS] Almost every payment is above 50 EUR and the customers pay by card | "What share of your receipts is under 10 EUR?" |
| A long contract with an acquirer just signed | [HYPOTHESIS] The POS contract carries a penalty for leaving before the new terminal is worth switching to | "When does your POS contract come up for renewal?" |
| No staff to show the QR | [HYPOTHESIS] An unattended activity with no till, no screen and no online checkout | "Where would a customer see the code or pick Satispay at checkout?" |

## Employers with a meal benefit exclusions

<!-- source: https://linkedin.com/in/ingrid-passarelli-05a2b530 -->
| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Under 50 employees | [HYPOTHESIS] The company is smaller than the 50 employees the founders' welfare roadshow selects, where a meal refund or a deal with the bar next door costs less to run | "How many employees would receive the vouchers?" |
| A contract locked by a tender | [HYPOTHESIS] A public body or a company that buys vouchers through a Consip lot or its own tender until a fixed date | "How do you buy your meal vouchers today, and until when?" |
| A canteen for everyone | [HYPOTHESIS] Every employee eats in a company canteen, so no meal benefit is paid | "Do your people get a meal benefit, a canteen, or neither?" |

## Counters that collect pagoPA exclusions

<!-- source: https://www.bancacredifarma.it/conti-correnti-incassi-pagamenti/satispay-business-e-connect/ -->
| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Not a Satispay Business merchant | The counter will not open a Satispay Business account, which Connect requires | "Do you already accept Satispay at the counter?" |
| No pagoPA notices presented | [HYPOTHESIS] The counter never collects health tickets, licence fees or other public notices | "How many pagoPA notices do your customers bring each week?" |
| pagoPA already on the POS | [HYPOTHESIS] The counter collects notices on a SmartPOS it is happy with, and its management software has no Connect integration | "How do you collect a pagoPA notice today, and in which software?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
