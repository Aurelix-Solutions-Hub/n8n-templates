# Weekly Amazon Keyword Rank Tracker results to Google Sheets

An n8n workflow template for the [Amazon Keyword Rank Tracker](https://apify.com/aurelix/amazon-keyword-rank-tracker) by Aurelix on the Apify Store.

**Where your ASINs rank in Amazon search for your keywords, organic and sponsored, with real moves since your last run.** Straight into your n8n workflow, with no code.

## Who it is for

- Sellers checking where their products rank for their main keywords
- PPC managers seeing whether organic rank rises after a campaign, and where ads appear
- Agencies reporting keyword rankings for several brands from one task
- Launch tracking: how fast a new ASIN climbs for its target keywords
- Competitor tracking: follow other brands' ASINs on the same keywords

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| keyword | asin | found | organic_position | changed |
|---|---|---|---|---|
| yoga mat | B0DG3WYD54 | True | 21 | False |
| yoga mat | B0DM3LZWM3 | True | 35 | False |
| wireless earbuds | B0HCXPZ3PY | True | 37 | False |

## What it does

For teams that want results pages in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the results pages it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-keyword-rank-tracker.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `keyword, asin, found, organic_position, organic_positions, previous_organic_range, changed`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/amazon-keyword-rank-tracker) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Amazon Keyword Rank Tracker on the Apify Store](https://apify.com/aurelix/amazon-keyword-rank-tracker)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon Keyword Rank Tracker on the Apify Store](https://apify.com/aurelix/amazon-keyword-rank-tracker) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-keyword-rank-tracker/)
