# Daily Canada Building Permits results to Google Sheets

An n8n workflow template for the [Canada Building Permits](https://apify.com/aurelix/canada-building-permits-scraper) by Aurelix on the Apify Store.

**Building permits and development applications from 7 Canadian cities: address, type, status, dates, value, applicant, contractor and Toronto planner contact.** Straight into your n8n workflow, with no code.

## Who it is for

- Builders, trades and suppliers finding new projects from fresh applications and permits
- Real estate investors and brokers tracking rezonings and site plans in their area
- Commercial real estate and retail teams spotting new restaurants, shops and changes of use
- Urban planners, journalists and residents tracking development in a ward

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| city | application_number | application_type | address | status |
|---|---|---|---|---|
| Calgary | BP2026-14894 | Residential Improvement Project | 83G MARBANK WY NE | Issued Permit |
| Winnipeg | 26-258241 MS | Mobile Signs | 1000 St James ST | Issued |
| Kitchener | 26125112 | Residential Building Permit | 24 TAVERNERS CRES | Issued |

## What it does

For teams that want applications in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only applications that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `canada-building-permits-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `city, application_number, application_type, address, status, issued_date, applicant, contractor_company`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/canada-building-permits-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Canada Building Permits on the Apify Store](https://apify.com/aurelix/canada-building-permits-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Canada Building Permits on the Apify Store](https://apify.com/aurelix/canada-building-permits-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/canada-building-permits-scraper/)
