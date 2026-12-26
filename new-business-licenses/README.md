# Daily New Business Licenses Scraper results to Google Sheets

An n8n workflow template for the [New Business Licenses Scraper](https://apify.com/aurelix/new-business-licenses) by Aurelix on the Apify Store.

**Newly licensed businesses from 11 US and Canadian city open-data portals in one schema, with category, issue date and address.** Straight into your n8n workflow, with no code.

## Who it is for

- Sales teams selling to new local businesses: payroll, POS, insurance, banking, telecom, web design
- Agencies and freelancers offering marketing, signage or bookkeeping to businesses that just opened
- Suppliers and distributors finding new restaurants, salons, contractors and retailers in their territory
- Market researchers tracking business openings by city and category

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| jurisdiction | business_name | dba_name | category | license_type |
|---|---|---|---|---|
| Chicago, IL | DO IT WITH BILL LLC | DO IT WITH BILL | Professional services | Regulated Business License |
| New York City, NY | SOUND DESIGN ALARM INC. | None | Retail | Electronics |
| Seattle, WA | CCS COFFEE HOUSE LLC | CC'S COFFEEHOUSE | Food and drink | Snack and Nonalcoholic Beverage Bars |

## What it does

For teams that want leads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only leads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `new-business-licenses.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `jurisdiction, business_name, dba_name, category, license_type, issue_date, address, zip_code, phone`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/new-business-licenses) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [New Business Licenses Scraper on the Apify Store](https://apify.com/aurelix/new-business-licenses)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [New Business Licenses Scraper on the Apify Store](https://apify.com/aurelix/new-business-licenses) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/new-business-licenses/)
