# Daily FMCSA API results to Google Sheets

An n8n workflow template for the [FMCSA API](https://apify.com/aurelix/fmcsa-carrier-api) by Aurelix on the Apify Store.

**FMCSA carriers by DOT, MC or name, plus new-authority leads: contacts, fleet, cargo, insurance, out of service.** Straight into your n8n workflow, with no code.

## Who it is for

- Insurance agents, factoring companies, ELD and fuel-card sellers reaching carriers the day their authority is granted
- Freight brokers vetting carriers: active authority, insurance on file, out-of-service orders and safety rating by DOT or MC number
- Dispatch services and trucking SaaS building lists of small fleets by state, cargo and power units
- Compliance teams and load boards tracking suspensions and reinstatements of the carriers they work with
- Analysts tracking new carrier registrations and fleet sizes by state

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| dot_number | legal_name | physical_state | power_units | event |
|---|---|---|---|---|
| 7299357 | GK FREIGHTLINK INC | CA | 1 | granted |
| 6582861 | RED RIVER RIDGE LOGISTICS | TN | 0 | granted |
| 8304876 | TRANSPORTES GARCIA LLC | IL | 1 | granted |

## What it does

For teams that want records in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only records that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `fmcsa-carrier-api.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `dot_number, legal_name, physical_state, power_units, event, event_date`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/fmcsa-carrier-api) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [FMCSA API on the Apify Store](https://apify.com/aurelix/fmcsa-carrier-api)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [FMCSA API on the Apify Store](https://apify.com/aurelix/fmcsa-carrier-api) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/fmcsa-carrier-api/)
