# Daily Google News Scraper results to Google Sheets

An n8n workflow template for the [Google News Scraper](https://apify.com/aurelix/google-news-scraper) by Aurelix on the Apify Store.

**Returns Google News articles by keyword, topic or site with decoded publisher links, past the 100-result limit, with optional full text.** Straight into your n8n workflow, with no code.

## Who it is for

- Brand and competitor tracking: only the new articles that mention a company or product
- PR and communications teams tracking coverage by publisher, country and language
- Researchers and analysts building news datasets for a topic over a date range
- AI and RAG pipelines that need recent articles with clean full text
- Investors and traders following news on tickers, sectors and central banks

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | publisher | query |
|---|---|---|
| Rising Demand Means It’s Hard to Find… | Bloomberg.com | electric vehicles |
| Trump wants to work with Democrats on… | The Hill | interest rates |
| Senegal’s farmers are working on… | The Washington Post | "climate change" -opinion |

## What it does

For teams that want articles in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only articles that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `google-news-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `published_at, title, publisher, url, query`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/google-news-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Google News Scraper on the Apify Store](https://apify.com/aurelix/google-news-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Google News Scraper on the Apify Store](https://apify.com/aurelix/google-news-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/google-news-scraper/)
