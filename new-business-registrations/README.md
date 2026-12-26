# Daily New Business Registrations results to Google Sheets

An n8n workflow template for the [New Business Registrations](https://apify.com/aurelix/new-business-registrations) by Aurelix on the Apify Store.

**Newly formed LLCs and corporations from the official Colorado, Connecticut and New York registries, with registered agent and the Connecticut business email.** Straight into your n8n workflow, with no code.

## Who it is for

- B2B sellers prospecting companies in their first weeks: payroll, insurance, banking, accounting, IT and telecom
- Agencies and freelancers offering websites, branding, marketing or bookkeeping to newly formed LLCs
- Local suppliers and service firms finding new companies in their cities or ZIP codes
- Market researchers counting new business formations by state, type and industry

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| registry_state | entity_name | entity_type | city | naics_description |
|---|---|---|---|---|
| CT | Newhall Electric LLC | LLC | Fairfield | Electrical Contractors and Other… |
| CO | Silver Harbor Technologies Inc | Corporation | Denver | None |
| NY | SUFFOLK ELEMENT MECHANICAL LLC | Domestic Limited Liability Company | ALBANY | None |

## What it does

For teams that want companies in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only companies that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `new-business-registrations.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `registry_state, entity_name, entity_type, formation_date, city, naics_description, business_email`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/new-business-registrations) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [New Business Registrations on the Apify Store](https://apify.com/aurelix/new-business-registrations)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [New Business Registrations on the Apify Store](https://apify.com/aurelix/new-business-registrations) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/new-business-registrations/)
