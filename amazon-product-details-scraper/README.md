# Weekly Amazon Product Details Scraper results to Google Sheets

An n8n workflow template for the [Amazon Product Details Scraper](https://apify.com/aurelix/amazon-product-details-scraper) by Aurelix on the Apify Store.

**Amazon product pages by ASIN on 4 marketplaces: price, list price, buy box, stock, BSR, variants.** Straight into your n8n workflow, with no code.

## Who it is for

- Sellers and brands tracking competitor prices, buy-box owners and stock
- Repricing and MAP checks: price to pay against list price, with the seller holding the buy box
- Catalog enrichment: titles, bullets, descriptions, images and variant ASINs for a list of ASINs
- Product research: Best Sellers Rank, rating histogram and review counts across a niche
- Feeding product facts into spreadsheets, BI tools or AI agents by ASIN

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| asin | title | price | listPrice | buyBoxSeller |
|---|---|---|---|---|
| B075JTR46M | Amazon Essentials Men's Fleece Open… | 10.88 | 13.7 | Amazon.com |
| B002G9UD8C | Carhartt Men's Iconic K288 Logo… | 44.99 | 59.99 | Amazon.com |
| B005EPRFKO | Hamilton Beach Fresh Grind Electric… | 32.98 | 34.78 | Amazon.ca |

## What it does

For teams that want products in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the products it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-product-details-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `asin, title, price, listPrice, buyBoxSeller, inStock, reviewCount`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/amazon-product-details-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Amazon Product Details Scraper on the Apify Store](https://apify.com/aurelix/amazon-product-details-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon Product Details Scraper on the Apify Store](https://apify.com/aurelix/amazon-product-details-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-product-details-scraper/)
