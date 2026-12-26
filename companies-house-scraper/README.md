# Daily Companies House Scraper results to Google Sheets

An n8n workflow template for the [Companies House Scraper](https://apify.com/aurelix/companies-house-scraper) by Aurelix on the Apify Store.

**Newly incorporated UK companies from Companies House: SIC codes, region, registered office, directors with roles.** Straight into your n8n workflow, with no code.

## Who it is for

- Accountants, bookkeepers and payroll firms reaching new limited companies in their town in their first weeks
- Business banks, insurers, web designers and telecoms selling to companies that just started trading
- Agencies and B2B SaaS teams building a list of new companies in their target SIC codes
- Analysts tracking new company formation by industry, region and company type

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company_name | company_number | locality | postal_code | uk_region |
|---|---|---|---|---|
| GINGER HOUSE PROPERTY LIMITED | 17563272 | Bury St. Edmunds | IP28 7DE | East of England |
| JACKNET LIMITED | 17563269 | Bishop Auckland | DL14 8QN | North East |
| REYNOLDS SURGICAL LIMITED | 17563268 | Newton Abbot | TQ12 5SS | South West |

## What it does

For teams that want companies in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only companies that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `companies-house-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company_name, company_number, incorporation_date, sic_codes, locality, postal_code, uk_region, officers_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/companies-house-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Companies House Scraper on the Apify Store](https://apify.com/aurelix/companies-house-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Companies House Scraper on the Apify Store](https://apify.com/aurelix/companies-house-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/companies-house-scraper/)
