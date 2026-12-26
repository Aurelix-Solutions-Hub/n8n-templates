# Weekly Google Maps Rank Tracker results to Google Sheets

An n8n workflow template for the [Google Maps Rank Tracker](https://apify.com/aurelix/google-maps-rank-tracker) by Aurelix on the Apify Store.

**Your Google Maps rank at every point of a geo-grid, with the top 3 businesses there and change since your last run.** Straight into your n8n workflow, with no code.

## Who it is for

- Local SEO agencies reporting a client's map pack visibility across a city, keyword by keyword
- Business owners checking where they show up on Google Maps outside their own street
- Franchise and multi-location teams comparing each branch's local rank on the same keywords
- Consultants measuring the effect of profile, review or category changes over repeat runs
- Sales teams finding businesses that rank poorly near their own address, as a prospect list

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| keyword | grid_row | grid_col | rank_label | top_1 |
|---|---|---|---|---|
| bbq | 1 | 1 | 9 | Shabuyaki Japanese BBQ & Hot Pot AYCE |
| bbq | 4 | 4 | 6 | True Texas BBQ |
| bbq | 5 | 3 | 1 | Franklin Barbecue |

## What it does

For teams that want grid points in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the grid points it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `google-maps-rank-tracker.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `keyword, grid_row, grid_col, rank_label`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/google-maps-rank-tracker) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Google Maps Rank Tracker on the Apify Store](https://apify.com/aurelix/google-maps-rank-tracker)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Google Maps Rank Tracker on the Apify Store](https://apify.com/aurelix/google-maps-rank-tracker) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/google-maps-rank-tracker/)
