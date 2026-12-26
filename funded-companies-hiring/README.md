# Daily Newly Funded Companies Hiring results to Google Sheets

An n8n workflow template for the [Newly Funded Companies Hiring](https://apify.com/aurelix/funded-companies-hiring) by Aurelix on the Apify Store.

**Companies that just raised money (SEC Form D), with their open roles and business contacts, with an only-new mode.** Straight into your n8n workflow, with no code.

## Who it is for

- SDRs and account executives: reach companies in the weeks after they raise, when budgets open and teams grow
- Recruiters and staffing agencies: pitch funded companies that are already hiring for roles you fill
- Agencies (dev shops, design, marketing, HR, payroll, office space): find companies whose open roles show the need you serve
- Founders and investors: track who raised in your sector and what they hire for next
- Sales ops: feed a CRM or Clay table with new raises plus hiring signals

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company_name | state | total_amount_sold | open_roles_count | job_board |
|---|---|---|---|---|
| Legora, Inc. | DE | 220820026 | 312 | Ashby |
| Serval Inc. | CA | 149212926 | 64 | Ashby |

## What it does

For teams that want hiring companies in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only hiring companies that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `funded-companies-hiring.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company_name, filing_date, state, total_amount_sold, open_roles_count, job_board, website`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/funded-companies-hiring) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Newly Funded Companies Hiring on the Apify Store](https://apify.com/aurelix/funded-companies-hiring)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Newly Funded Companies Hiring on the Apify Store](https://apify.com/aurelix/funded-companies-hiring) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/funded-companies-hiring/)
