# Daily Amazon Seller Information Lookup results to Google Sheets

An n8n workflow template for the [Amazon Seller Information Lookup](https://apify.com/aurelix/amazon-seller-scraper) by Aurelix on the Apify Store.

**Amazon seller profiles by seller ID or link: store name, rating, feedback, business name, address and storefront products.** Straight into your n8n workflow, with no code.

## Who it is for

- Brands checking who sells their products: seller rating, feedback and registered company
- Agencies and service providers building lists of Amazon sellers by country with VAT numbers
- Sellers tracking a competitor's storefront for new listings
- Marketplace due diligence: feedback trend over 30 days, 90 days, 12 months and lifetime
- Enriching a list of buy-box seller IDs from product data

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| seller_id | seller_name | rating | positive_percent_12m | ratings_12m |
|---|---|---|---|---|
| A294P4X9EWVXLJ | AnkerDirect | 4.9 | 99 | 25500 |
| A26IARTK95WZE9 | Drink LMNT | 4.5 | 87 | 2365 |
| A108CD2TZIPLC5 | HengRuiwy | 3.9 | 75 | 130 |

## What it does

For teams that want sellers in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only sellers that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-seller-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `seller_id, seller_name, rating, positive_percent_12m, ratings_12m, business_name, business_country`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/amazon-seller-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Amazon Seller Information Lookup on the Apify Store](https://apify.com/aurelix/amazon-seller-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon Seller Information Lookup on the Apify Store](https://apify.com/aurelix/amazon-seller-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-seller-scraper/)
