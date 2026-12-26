# Daily App Store & Google Play Scraper API results to Google Sheets

An n8n workflow template for the [App Store & Google Play Scraper API](https://apify.com/aurelix/app-store-google-play-scraper) by Aurelix on the Apify Store.

**App Store and Google Play apps and reviews in one schema: ratings, versions, review text and replies.** Straight into your n8n workflow, with no code.

## Who it is for

- Product and growth teams tracking their own app's new reviews, both stores in one sheet
- Competitor research: ratings, installs, prices, update cadence and what users complain about
- App Store Optimization: top-chart ranks by category and country, with full app details
- Market sizing: every app of a publisher, with ratings and Google Play install brackets
- Feeding review text to an LLM for sentiment, feature requests and bug themes

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| type | store | app_id | title | rating |
|---|---|---|---|---|
| app | app_store | 570060128 | Duolingo: Learn Languages | 4.72 |
| app | google_play | com.duolingo | Duolingo: Learn Languages | 4.75 |
| review | app_store | 570060128 | Duolingo: Learn Languages | 5 |

## What it does

For teams that want apps in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only apps that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `app-store-google-play-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `type, store, app_id, title, rating, ratings_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/app-store-google-play-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [App Store & Google Play Scraper API on the Apify Store](https://apify.com/aurelix/app-store-google-play-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [App Store & Google Play Scraper API on the Apify Store](https://apify.com/aurelix/app-store-google-play-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/app-store-google-play-scraper/)
