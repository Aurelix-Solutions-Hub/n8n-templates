# Daily Amazon International Scraper results to Google Sheets

An n8n workflow template for the [Amazon International Scraper](https://apify.com/aurelix/amazon-international-search) by Aurelix on the Apify Store.

**Amazon search results on amazon.in, .de, .co.jp and .co.uk: position, ASIN, local price, rating, reviews and sponsored flag.** Straight into your n8n workflow, with no code.

## Who it is for

- Sellers expanding to Europe, Japan or India sizing a niche: prices, ratings and review counts of every result page
- Brands checking how their products rank for local keywords on amazon.de or amazon.co.jp
- Price research across marketplaces in local currency, with list prices and deal badges
- Agencies tracking which ASINs enter a German or Indian search each day (only-new mode)
- ASIN discovery for later detail scraping

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| position | sponsored | asin | title | price |
|---|---|---|---|---|
| 1 | False | B0HPF3BFWS | Wireless Earbuds TWS in-Ear Bluetooth… | 249 |
| 2 | False | B0HP96M29Y | MANNQUEN Wireless Bluetooth Earbuds,… | 269 |
| 3 | False | B0GSCHVL4T | M19 Wireless Earbuds TWS Bluetooth… | 290 |

## What it does

For teams that want amazon.in products in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only amazon.in products that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-international-search.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `position, sponsored, asin, title, price, currency, rating, reviews_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/amazon-international-search) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Amazon International Scraper on the Apify Store](https://apify.com/aurelix/amazon-international-search)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon International Scraper on the Apify Store](https://apify.com/aurelix/amazon-international-search) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-international-search/)
