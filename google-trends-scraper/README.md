# Weekly Google Trends by Region results to Google Sheets

An n8n workflow template for the [Google Trends by Region](https://apify.com/aurelix/google-trends-scraper) by Aurelix on the Apify Store.

**Google Trends interest over time, by region and rising queries for any number of keywords, plus trending searches.** Straight into your n8n workflow, with no code.

## Who it is for

- SEO and content teams ranking hundreds of keyword ideas by real search interest
- E-commerce and product teams spotting seasonal peaks and rising product searches
- Market researchers comparing brands or products across states, metro areas and cities
- Newsrooms and social teams checking what is trending now in each country
- Analysts and data scientists feeding search-interest series into dashboards and models

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| keyword | average_interest | peak_interest | peak_time | latest_interest |
|---|---|---|---|---|
| air fryer | 66.68 | 100 | 2026-04-12T00:00:00Z | 55 |
| pickleball | 26.57 | 41 | 2026-04-12T00:00:00Z | 20 |
| solar panels | 8.94 | 25 | 2026-08-09T00:00:00Z | 8 |

## What it does

For teams that want results in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the results it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `google-trends-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `keyword, average_interest, peak_interest, peak_time, latest_interest, top_related_query`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/google-trends-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Google Trends by Region on the Apify Store](https://apify.com/aurelix/google-trends-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Google Trends by Region on the Apify Store](https://apify.com/aurelix/google-trends-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/google-trends-scraper/)
