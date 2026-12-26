# Daily Tennis Odds Scraper results to Google Sheets

An n8n workflow template for the [Tennis Odds Scraper](https://apify.com/aurelix/tennis-odds-scraper) by Aurelix on the Apify Store.

**Tennis results and upcoming matches with closing odds per bookmaker and implied probabilities.** Straight into your n8n workflow, with no code.

## Who it is for

- Bettors and tipsters measuring closing-line value: compare the price you took with the closing average
- Modellers backtesting Elo or serve/return models against market-implied probabilities
- Odds and trading analysts comparing closing prices across 12-18 bookmakers
- Media, apps and newsletters publishing results and tomorrow's order of play with prices

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| player1 | player2 | score | closing_avg_p1 | closing_avg_p2 |
|---|---|---|---|---|
| Fils A. | Machac T. | 6-3 7-6(4) | 1.553 | 2.427 |
| Struff J. | Tirante T. | 6-7(5) 6-3 7-6(3) | 1.42 | 2.838 |
| Alcaraz C. | Michelsen A. | 7-6(4) 6-3 | 1.167 | 5.023 |

## What it does

For teams that want matches in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only matches that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tennis-odds-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `player1, player2, score, closing_avg_p1, closing_avg_p2, implied_prob_p1, tournament, round, surface, bookmakers_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tennis-odds-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Tennis Odds Scraper on the Apify Store](https://apify.com/aurelix/tennis-odds-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Tennis Odds Scraper on the Apify Store](https://apify.com/aurelix/tennis-odds-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tennis-odds-scraper/)
