# Daily NPI Lookup & Registry Search results to Google Sheets

An n8n workflow template for the [NPI Lookup & Registry Search](https://apify.com/aurelix/npi-registry-search) by Aurelix on the Apify Store.

**NPI registry lookup over the official CMS NPPES API: organizations and providers by taxonomy, name, place or NPI number.** Straight into your n8n workflow, with no code.

## Who it is for

- Healthcare market research: how many pharmacies, home health agencies or clinics a state or ZIP area has
- Credentialing and compliance teams checking an NPI's status, taxonomy and license
- Health-tech and data teams building or refreshing a provider directory
- Payer, billing and claims teams matching NPI numbers to names and addresses
- Analysts listing organizations registered recently in a specialty

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| npi | name | primary_taxonomy |
|---|---|---|
| 1730583931 | BARRE PHARMACY LLC | Pharmacy, Community/Retail Pharmacy |
| 1346285921 | BEAUCHAMP & O'ROURKE INC. | Pharmacy, Community/Retail Pharmacy |
| 1356294748 | CANAL STREET PHARMACY, LLC | Pharmacy, Community/Retail Pharmacy |

## What it does

For teams that want providers in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only providers that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `npi-registry-search.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `npi, name, primary_taxonomy, enumeration_date`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/npi-registry-search) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [NPI Lookup & Registry Search on the Apify Store](https://apify.com/aurelix/npi-registry-search)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [NPI Lookup & Registry Search on the Apify Store](https://apify.com/aurelix/npi-registry-search) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/npi-registry-search/)
