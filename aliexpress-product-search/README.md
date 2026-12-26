# Weekly AliExpress product research to Google Sheets

An n8n workflow template for the [AliExpress Scraper](https://apify.com/aurelix/aliexpress-product-search) by Aurelix on the Apify Store.

**AliExpress search results by keyword: price, discount, rating, units sold, ship-from country and sponsored flag.** Straight into your n8n workflow, with no code.

## Who it is for

- Dropshippers researching which products in a niche sell the most
- E-commerce sellers checking AliExpress prices and discounts before sourcing
- Product researchers checking a niche for new listings
- Analysts comparing prices, ratings and units sold across search terms

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| query | position | title | price | original_price |
|---|---|---|---|---|
| pet hair remover | 1 | Pet Hair Remover Glove Portable… | 1.12 | 2.6 |
| pet hair remover | 2 | Pet Hair Remover Portable Washable… | 1.09 | 30.04 |
| pet hair remover | 3 | Self Cleaning Reusable Double Sided… | 1.09 | 6.06 |

## What it does

For dropshippers and e-commerce sellers researching products. Every Monday at 08:00, the workflow searches AliExpress for your keywords sorted by orders, and appends only products not seen in earlier runs (price, discount, rating, units sold, ship-from) to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `aliexpress-product-search.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `scraped_at, query, position, title, price, original_price, discount_pct, currency, rating, sold_count, ship_from, product_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.055 per run at most on Apify's free plan for 30 products (one keyword): $1.80 per 1,000 products plus a $0.001 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/aliexpress-product-search) for current prices.

## Change it

Add keywords to `queries`, switch the `sort` in the Apify node's JSON to `price-asc`, or filter on `sold_count` in the Code node to keep only proven sellers.

## Links

- Actor: [AliExpress Scraper on the Apify Store](https://apify.com/aurelix/aliexpress-product-search)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [AliExpress Scraper on the Apify Store](https://apify.com/aurelix/aliexpress-product-search) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/aliexpress-product-search/)
