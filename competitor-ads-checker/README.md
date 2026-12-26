# Daily Competitor Ads Checker results to Google Sheets

An n8n workflow template for the [Competitor Ads Checker](https://apify.com/aurelix/competitor-ads-checker) by Aurelix on the Apify Store.

**One profile per brand: runs ads yes/no, active and total ads, first and last seen, landing domains, formats and regions.** Straight into your n8n workflow, with no code.

## Who it is for

- Agencies qualifying local business leads: who already spends on ads and who does not
- Marketers sizing up a list of competitors' ad activity per library in one table
- B2B sellers of ad, creative and analytics services finding companies that actively advertise
- Analysts tracking when brands started or stopped advertising, with landing domains and formats

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| brand | runs_ads | active_ads | total_ads |
|---|---|---|---|
| Gymshark | yes | 4472 | 70001 |
| Huel | yes | 1207 | 6780 |
| Glossier | yes | 876 | 3012 |

## What it does

For teams that want brand profiles in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only brand profiles that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `competitor-ads-checker.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `brand, runs_ads, advertising_on, active_ads, total_ads, first_seen, landing_domains`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/competitor-ads-checker) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Competitor Ads Checker on the Apify Store](https://apify.com/aurelix/competitor-ads-checker)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Competitor Ads Checker on the Apify Store](https://apify.com/aurelix/competitor-ads-checker) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/competitor-ads-checker/)
