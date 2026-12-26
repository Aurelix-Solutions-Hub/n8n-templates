# Daily Polymarket Odds Scraper results to Google Sheets

An n8n workflow template for the [Polymarket Odds Scraper](https://apify.com/aurelix/polymarket-odds-tracker) by Aurelix on the Apify Store.

**Polymarket outcomes with implied probability, bid/ask, volume and results, plus price history and price moves.** Straight into your n8n workflow, with no code.

## Who it is for

- Analysts and researchers tracking what prediction markets price for elections, rates, crypto and world events
- Journalists and newsletters publishing today's odds and the biggest moves since yesterday
- Quant and data teams backtesting against market-implied probabilities with full price history
- AI agents and dashboards that need current probabilities for a question in one call

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| event_title | question | outcome | probability_pct | best_bid |
|---|---|---|---|---|
| Republican Presidential Nominee 2028 | Will John McEntee win the 2028… | Yes | 3.55 | 0.035 |
| Republican Presidential Nominee 2028 | Will John Thune win the 2028… | Yes | 0.05 | None |
| Republican Presidential Nominee 2028 | Will Nikki Haley win the 2028… | Yes | 0.9 | 0.008 |

## What it does

For teams that want outcomes in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only outcomes that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `polymarket-odds-tracker.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `event_title, question, outcome, probability_pct, best_bid, best_ask, volume_24h, liquidity`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/polymarket-odds-tracker) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Polymarket Odds Scraper on the Apify Store](https://apify.com/aurelix/polymarket-odds-tracker)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Polymarket Odds Scraper on the Apify Store](https://apify.com/aurelix/polymarket-odds-tracker) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/polymarket-odds-tracker/)
