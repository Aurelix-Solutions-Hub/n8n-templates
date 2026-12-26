# Daily Agoda API (Unofficial) results to Google Sheets

An n8n workflow template for the [Agoda API (Unofficial)](https://apify.com/aurelix/agoda-reviews-scraper) by Aurelix on the Apify Store.

**Agoda and Booking.com guest reviews with owner replies, ratings, hotel scores and sub-scores, by hotel link, ID or name.** Straight into your n8n workflow, with no code.

## Who it is for

- Hotel and revenue managers tracking new reviews of their own property and their competitive set
- Reputation-management agencies and SaaS tools pulling reviews for many client hotels in one run
- Travel analysts comparing cleanliness, location and service sub-scores across a city's hotels
- Feeding review text to an LLM for sentiment, complaint themes and reply drafting
- Researchers studying guest satisfaction by traveller type, country of origin and length of stay

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| hotel_name | source | rating | title | traveller_type |
|---|---|---|---|---|
| The Peninsula Bangkok | Agoda | 10 | Excellent | Couple |
| The Peninsula Bangkok | Agoda | 10 | Perfect | Group |
| The Peninsula Bangkok | Agoda | 9.2 | Always a great option | Group |

## What it does

For teams that want reviews in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only reviews that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `agoda-reviews-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `hotel_name, source, rating, title, traveller_type, reviewer_country, agoda_score`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/agoda-reviews-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Agoda API (Unofficial) on the Apify Store](https://apify.com/aurelix/agoda-reviews-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Agoda API (Unofficial) on the Apify Store](https://apify.com/aurelix/agoda-reviews-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/agoda-reviews-scraper/)
