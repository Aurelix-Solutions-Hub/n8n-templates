# Daily Vinted Scraper results to Google Sheets

An n8n workflow template for the [Vinted Scraper](https://apify.com/aurelix/vinted-scraper) by Aurelix on the Apify Store.

**Returns new Vinted listings for any search: title, price, currency, brand, size, condition, photo and link.** Straight into your n8n workflow, with no code.

## Who it is for

- Resellers catching underpriced listings minutes after they go up
- Collectors tracking a brand, model or size on several Vinted countries
- Price research: what a model sells for across Vinted countries and conditions
- Feeding new listings into Slack, Google Sheets, n8n or an AI agent for scoring

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | price | currency | brand | size |
|---|---|---|---|---|
| Air Jordan 1 High Zoom lila in 45,5 | 24 | EUR | Jordan | 45,5 |
| Jordan 1 Mid Tartane Swoosh | 40 | EUR | Jordan | 42,5 |
| Stone Island Zip Hoodie | 64.99 | GBP | Stone Island | M |

## What it does

For teams that want listings in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only listings that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `vinted-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, price, currency, brand, size, condition, url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/vinted-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Vinted Scraper on the Apify Store](https://apify.com/aurelix/vinted-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Vinted Scraper on the Apify Store](https://apify.com/aurelix/vinted-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/vinted-scraper/)
