# Weekly report: who runs sponsored ads on your Amazon keywords

An n8n workflow template for the [Amazon Search Results Scraper](https://apify.com/aurelix/amazon-product-search) by Aurelix on the Apify Store.

**Amazon search results for any keyword: position, ASIN, price, rating, reviews, Prime and sponsored flag.** Straight into your n8n workflow, with no code.

## Who it is for

- Sellers and brands tracking where their products rank for their main keywords, organic and sponsored
- PPC managers seeing which competitors buy ads on a keyword and at what price
- Product researchers sizing a niche: prices, ratings and review counts of every result page
- Price tracking of a keyword's top results, with list prices and deal badges
- Catalog and ASIN discovery for later detail scraping

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| position | sponsored | asin | title | price |
|---|---|---|---|---|
| 1 | True | B07Z8G97PY | BLACK+DECKER One Touch Coffee… | 25.99 |
| 2 | True | B0FH35Y5K4 | AMZCHEF Burr Coffee Grinder, 48… | 89.99 |
| 5 | False | B005EPRFKO | Hamilton Beach Fresh Grind Electric… | 21.93 |

## What it does

For Amazon brands, agencies and sellers checking who pays to appear on their search terms. Every Monday at 08:00, the workflow runs Amazon searches for your keywords and appends one row per sponsored product (keyword, position, a brand guess from the first word of the title, ASIN, title, price, rating) to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-sponsored-brands-report.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `scraped_at, search_keyword, position, brand_guess, asin, title, price, rating, reviews_count, product_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.026 per run at most on Apify's free plan for 60 results (one keyword): $0.10 per 1,000 products plus a $0.02 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/amazon-product-search) for current prices.

## Change it

Amazon shows ads mostly to home connections, so on the default datacenter proxy some runs see few or no ads; for a fuller report set `proxyConfiguration: { useApifyProxy: true, apifyProxyGroups: ['RESIDENTIAL'] }` in the Apify node's JSON (a paid add-on per page, see the Store page). Add keywords to `searches`, or remove the `p.sponsored === true` check in the Code node to log organic positions too.

## Links

- Actor: [Amazon Search Results Scraper on the Apify Store](https://apify.com/aurelix/amazon-product-search)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon Search Results Scraper on the Apify Store](https://apify.com/aurelix/amazon-product-search) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-product-search/)
