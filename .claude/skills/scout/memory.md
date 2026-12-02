---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-25 | company | site pages, server-rendered | Exa fetch, several URLs per call | /welfare/buoni-pasto/ and /welfare/buoni-acquisto/ returned CRAWL_NOT_FOUND, /welfare/flexben/ returned the Welfare home |
| 2026-11-25 | company | newsroom releases | Exa search highlights | the newsroom index lists titles only |
| 2026-11-25 | company | fee tabs for e-commerce and vending | none | the tabs did not render in the fetched text; Playwright locked by another browser |
| 2026-11-25 | company | LinkedIn, founders, press | Exa search | none; Firecrawl not called |
| 2026-11-25 | competitors | competitor site pages, server-rendered | Exa fetch, several URLs per call | edenred.it/esercenti timed out, edenred.it/buoni-acquisto and two guessed nexi.it paths returned CRAWL_NOT_FOUND, bancomatpay.it returned CRAWL_UNKNOWN_ERROR on three pages |
| 2026-11-25 | competitors | pricing and fee sheets, bank PDFs | Exa search highlights | none; Nexi and Bancomat Pay fees come from nexi.it plan blocks and the Intesa Sanpaolo information sheet |
| 2026-11-25 | competitors | LinkedIn company pages | none | edenred-italia and bancomat-spa returned ENTITY_NOT_FOUND, nexi-group resolved to a different entity (Luxembourg, 1 employee) |
| 2026-11-25 | competitors | review sites, regulator, press | Exa search | none; Trustpilot, Altroconsumo and AGCM text came back in highlights; Playwright and Firecrawl not called |
| 2026-11-25 | audience | LinkedIn people profiles and posts | Exa search with category:people, highlights carry experience and recent posts | none; a post's full text truncated after about 600 characters |
| 2026-11-25 | audience | job ads (Ashby board, LinkedIn jobs) | Exa search highlights; the Ashby board index by Exa fetch | the LinkedIn jobs page lists titles only; two ads read through third-party mirrors (simplify.jobs, digitaldiversityweek.it) |
| 2026-11-25 | audience | Welfare and Business pages, testimonial wall | Exa fetch, several URLs per call; the testimonials come back in search highlights, not in the fetch | the case-study page is a form-gated resource, only the testimonial strip is public |
| 2026-11-25 | audience | partner and press pages for Connect, PDF decks | Exa search highlights | none; no Connect sales role found on the board; Firecrawl and Playwright not called |
| 2026-11-25 | audience-deep | Reddit threads | none | Exa fetch returned SOURCE_NOT_AVAILABLE on three reddit.com thread URLs; Exa search surfaces no Reddit text for merchants, HR or pharmacists, only aggregator articles naming threads; Playwright not tried |
| 2026-11-25 | audience-deep | regional and trade press, association pages, forums (forum.italia.it, condominioweb, finanzaonline) | Exa search highlights, long, usually whole article | none; La Stampa and Corriere pieces came back in full; Il Sole 24 Ore question column paywalled |
| 2026-11-25 | audience-deep | Trustpilot, App Store review pages | Exa search highlights, first page of reviews only | 3-star band is 1% to 4% of volume, too thin to read; G2 returned category averages only; Capterra not returned |
| 2026-11-25 | audience-deep | job ads (company career pages, Randstad, Manpower, cercolavoro) | Exa search, one query returned seven usable ads in Italy | the query also returned one Belgian ad, dropped |
| 2026-11-26 | narrative | Satispay site pages, landing page and resource hub | Exa fetch, several URLs per call; gated resource pages (guides, webinar) come back in search highlights with title and promise only | the resource hub index lists titles without descriptions for most items; the rating platform name is lost in the text |
| 2026-11-26 | narrative | newsroom releases, SWG research, Adyen release, legal-hub terms | Exa search highlights, whole release usually returned; fetch for one release by URL | none; the Satispay POS sales page and FAQ were not found, the POS terms came through Finanza Digitale |
| 2026-11-26 | narrative | pharmacy channel pages (bank, software house, Federfarma press), competitor giveaways | Exa search with includeDomains for the competitor sites | a guessed resource URL (altroconsumo-satispay) resolved on the first try; the 10 search cap was reached, Playwright and Firecrawl not called |
| 2026-11-26 | voice | stylesheet and font loader of satispay.com | Playwright to list the stylesheet and font links and the computed styles, then Exa fetch of the stylesheet URL (199,547 characters, saved to a file and counted by python) | none; the home redirects to /it-it/privati/; the header logo is an inline SVG the page read did not isolate |
| 2026-11-26 | voice | LinkedIn company page and founders' profiles | Exa fetch of the profile URLs (the record carries a Social list of posts with date, reactions and first lines) and Exa search with includeDomains linkedin.com | the profile post lists are cut by the character cap (company at 2026-10-12, Dalmasso at 2026-09-21); likes and reshares are mixed with own posts |
| 2026-11-26 | voice | Meta Ad Library, LinkedIn Ad Library | Playwright to the Meta Ad Library | HTTP 403 on the Meta Ad Library; the LinkedIn Ad Library not requested, call budget reached |
| 2026-11-26 | voice | campaign and agency pages, trade press | Exa search highlights, usually the whole piece | none; Firecrawl not called |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
