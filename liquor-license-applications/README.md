# Daily Liquor License Applications results to Google Sheets

An n8n workflow template for the [Liquor License Applications](https://apify.com/aurelix/liquor-license-applications) by Aurelix on the Apify Store.

**New liquor license applications and new licenses from California, Texas, New York, Missouri, Washington and Ontario.** Straight into your n8n workflow, with no code.

## Who it is for

- POS, payments and restaurant software sellers reaching bars and restaurants before they open
- Beer, wine and spirits distributors and suppliers finding new on-premise and off-premise accounts
- Insurance brokers quoting liquor liability for new licensees
- Restaurant equipment, staffing, cleaning, signage and security firms building a prospect list
- Analysts tracking new bar, restaurant and liquor store openings by state and city

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| state | status | dba | business_name | license_type |
|---|---|---|---|---|
| CA | applied | THE OLD GERMAN DELICATESSEN | WADE HOSPITALITY GROUP | On-Sale Beer |
| TX | pending | Salon Monte Carlo | Salon Monte Carlo LLC | Food and Beverage Certificate |
| NY | applied | TRINITY OPULENCE | TRINITY PROVINCE LLC | Catering Establishment |

## What it does

For teams that want leads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only leads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `liquor-license-applications.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `state, status, date, dba, business_name, license_type, city, application_type`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/liquor-license-applications) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Liquor License Applications on the Apify Store](https://apify.com/aurelix/liquor-license-applications)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Liquor License Applications on the Apify Store](https://apify.com/aurelix/liquor-license-applications) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/liquor-license-applications/)
