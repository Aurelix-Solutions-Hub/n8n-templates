# Weekly Shopify Best Sellers Tracker results to Google Sheets

An n8n workflow template for the [Shopify Best Sellers Tracker](https://apify.com/aurelix/shopify-best-sellers-tracker) by Aurelix on the Apify Store.

**Competitor Shopify stores' best-sellers, new products, price changes, stock-outs and restocks since your last run, plus catalogue summary.** Straight into your n8n workflow, with no code.

## Who it is for

- Shopify store owners checking competitors' new products and price moves
- Brands spotting when a competitor sells out or restocks a product
- Dropshippers seeing which products competing stores list as best-sellers
- Agencies sending clients a competitor report in Google Sheets

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| record_type | store_domain | rank | title | price_min |
|---|---|---|---|---|
| store_summary | warmlydecor.com | None | None | None |
| best_seller | warmlydecor.com | 1 | Motion Sensor LED Night Lights | 10.95 |
| best_seller | warmlydecor.com | 2 | Brien - Solar Lawn Lights | 64.95 |

## What it does

For teams that want rows in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the rows it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `shopify-best-sellers-tracker.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `record_type, store_domain, rank, title, price_min, currency, available, best_sellers_source`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/shopify-best-sellers-tracker) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Shopify Best Sellers Tracker on the Apify Store](https://apify.com/aurelix/shopify-best-sellers-tracker)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Shopify Best Sellers Tracker on the Apify Store](https://apify.com/aurelix/shopify-best-sellers-tracker) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/shopify-best-sellers-tracker/)
