# Daily Recently Funded Companies API results to Google Sheets

An n8n workflow template for the [Recently Funded Companies API](https://apify.com/aurelix/recently-funded-companies) by Aurelix on the Apify Store.

**US companies that just filed an SEC Form D: amount raised, industry, state, executives, confirmed website.** Straight into your n8n workflow, with no code.

## Who it is for

- Sales teams selling to newly funded startups: software, recruiting, banking, insurance, office space
- Recruiters and staffing agencies reaching companies that just raised money and will hire
- VCs, angels and analysts tracking private rounds by sector and state
- Lenders, accountants and law firms finding companies at the moment they need advisers

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company_name | state | industry_group | total_offering_amount | total_amount_sold |
|---|---|---|---|---|
| Newcoda, Inc. | FL | Other Technology | 1800000 | 1265000 |
| BlueHealer Inc. | MD | Biotechnology | 1 | 1 |
| DATA I/O CORP | WA | Other Technology | 3000000 | 3000000 |

## What it does

For teams that want filings in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only filings that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `recently-funded-companies.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company_name, filing_date, state, industry_group, total_offering_amount, total_amount_sold, date_of_first_sale, signer_title, website`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/recently-funded-companies) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Recently Funded Companies API on the Apify Store](https://apify.com/aurelix/recently-funded-companies)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Recently Funded Companies API on the Apify Store](https://apify.com/aurelix/recently-funded-companies) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/recently-funded-companies/)
