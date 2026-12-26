# Daily Merge CSV Files & Datasets results to Google Sheets

An n8n workflow template for the [Merge CSV Files & Datasets](https://apify.com/aurelix/dataset-merge-dedup) by Aurelix on the Apify Store.

**Merges datasets, CSV, JSON and Excel files and removes duplicates with careful URL, email and number matching.** Straight into your n8n workflow, with no code.

## Who it is for

- Combining the results of several scraper runs into one lead list without repeats
- Passing on only new rows from a repeat scraper run to Google Sheets, a CRM or Slack
- Cleaning a CSV or Excel export: one row per website, email or phone
- Joining files from different tools that spell the same URL or email differently

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| name | website | city | category | rating |
|---|---|---|---|---|
| Northwind Coffee Roasters | northwindcoffeeroasters.example | Toronto | cafe | 4.0 |
| URBAN SPROUT GROCERS | http://urbansproutgrocers.example?utm_… | Victoria | None | None |

## What it does

For teams that want rows in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only rows that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `dataset-merge-dedup.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `name, website, city, category, rating, _source`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/dataset-merge-dedup) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Merge CSV Files & Datasets on the Apify Store](https://apify.com/aurelix/dataset-merge-dedup)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Merge CSV Files & Datasets on the Apify Store](https://apify.com/aurelix/dataset-merge-dedup) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/dataset-merge-dedup/)
