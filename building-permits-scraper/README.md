# Daily New York Building Permits Scraper results to Google Sheets

An n8n workflow template for the [New York Building Permits Scraper](https://apify.com/aurelix/building-permits-scraper) by Aurelix on the Apify Store.

**Building permits from 11 US city open-data portals in one schema, with value, status, contractor, owner and applicant.** Straight into your n8n workflow, with no code.

## Who it is for

- Contractors and subcontractors finding new projects to bid on, e.g. solar, roofing or ADUs
- Building-material and equipment suppliers targeting contractor companies with fresh permits
- Construction and real-estate analysts tracking project value and activity by neighbourhood
- Lead-generation services sending clients a list of new high-value permits

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| city | permit_number | permit_type | address | valuation |
|---|---|---|---|---|
| Austin | 2026-142494 EP | Electrical Permit | 10 LAS BRISAS DR | None |
| New Orleans | 26-31948-ROOF | Residential Re-Roofing | 4725 Tchoupitoulas St | 21642 |
| Chicago | 101044829 | SIGNS | 33 W ILLINOIS ST | 6750 |

## What it does

For teams that want permits in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only permits that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `building-permits-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `city, permit_number, permit_type, address, valuation, issued_date, contractor_company, contractor_phone, owner_name`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/building-permits-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [New York Building Permits Scraper on the Apify Store](https://apify.com/aurelix/building-permits-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [New York Building Permits Scraper on the Apify Store](https://apify.com/aurelix/building-permits-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/building-permits-scraper/)
