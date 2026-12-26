# Weekly Best Buy Canada Scraper API results to Google Sheets

An n8n workflow template for the [Best Buy Canada Scraper API](https://apify.com/aurelix/best-buy-canada-scraper) by Aurelix on the Apify Store.

**Best Buy Canada search results: CAD price, sale savings, rating, reviews and seller, plus optional UPC and specs.** Straight into your n8n workflow, with no code.

## Who it is for

- Canadian retailers and resellers tracking Best Buy prices and sales
- Deal sites and newsletters finding products that just went on sale
- Brands checking how marketplace sellers price their products on bestbuy.ca
- Analysts comparing ratings and review counts across a product category

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| query | position | title | price | regular_price |
|---|---|---|---|---|
| air fryer | 1 | Ninja Max XL Air Fryer - 5.2L (5.5QT)… | 199.99 | 199.99 |
| air fryer | 2 | Ninja Air Fryer Pro 4-in-1 - 4.7L… | 99.99 | 179.99 |
| air fryer | 3 | Philips 3000 Series Dual Basket Air… | 129.99 | 299.99 |

## What it does

For teams that want products in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the products it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `best-buy-canada-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `query, position, title, price, regular_price, rating, reviews_count, seller`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/best-buy-canada-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Best Buy Canada Scraper API on the Apify Store](https://apify.com/aurelix/best-buy-canada-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Best Buy Canada Scraper API on the Apify Store](https://apify.com/aurelix/best-buy-canada-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/best-buy-canada-scraper/)
