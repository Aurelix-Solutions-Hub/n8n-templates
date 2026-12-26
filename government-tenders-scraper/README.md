# Weekly government tenders email alert (SAM.gov, CanadaBuys, TED)

An n8n workflow template for the [Government Tenders Scraper](https://apify.com/aurelix/government-tenders-scraper) by Aurelix on the Apify Store.

**Open tenders from SAM.gov, CanadaBuys and EU TED in one table: buyer, codes, value, deadline, contact and link.** Straight into your n8n workflow, with no code.

## Who it is for

- Contractors and suppliers getting a list of new tenders in their NAICS, UNSPSC or CPV codes
- Bid consultants tracking US, Canadian and EU tenders for several clients
- Sales teams finding public-sector buyers for what they sell
- Analysts tracking public procurement by buyer, category and value

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| source | title | buyer | country | status |
|---|---|---|---|---|
| sam.gov | Post Quantum Cryptography (PQC)… | GENERAL SERVICES ADMINISTRATION | US | open |
| sam.gov | CGC DILIGENCE TUG SERVICES | HOMELAND SECURITY, DEPARTMENT OF | US | open |
| canadabuys | Motor Grader | Government of the Northwest… | CA | open |

## What it does

For companies that bid on public contracts. Every Monday at 08:00, the workflow reads the last 7 days of official tender notices from SAM.gov, CanadaBuys and TED, keeps those matching your keywords and not sent before, and emails a digest (title, buyer, country, closing date, value, link).

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > email.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `government-tenders-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create an **SMTP** credential and select it on **Send digest email** (or swap the node for Gmail / Outlook).
4. Open **Set search** and change the values: what to search, the email target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.066 per run at most on Apify's free plan for up to 30 tenders (10 per source): $2.00 per 1,000 tenders plus a $0.006 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/government-tenders-scraper) for current prices.

## Change it

Narrow with `countries`, `naicsCodes`, `unspscCodes` or `cpvCodes` in the Apify node's JSON, or switch to a daily schedule with `daysBack: 1`.

## Links

- Actor: [Government Tenders Scraper on the Apify Store](https://apify.com/aurelix/government-tenders-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Government Tenders Scraper on the Apify Store](https://apify.com/aurelix/government-tenders-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/government-tenders-scraper/)
