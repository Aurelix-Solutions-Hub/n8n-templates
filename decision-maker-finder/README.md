# Daily Decision Maker Finder results to Google Sheets

An n8n workflow template for the [Decision Maker Finder](https://apify.com/aurelix/decision-maker-finder) by Aurelix on the Apify Store.

**Founders, CEOs, VPs and department heads from company team pages, with title, seniority and function.** Straight into your n8n workflow, with no code.

## Who it is for

- SDRs mapping the founders, C-suite and VPs at target accounts
- Agencies and consultants finding the marketing or sales lead at each prospect
- Recruiters identifying the head of a department before reaching out
- Account-based marketing teams checking who leads each function at a company
- Sales teams tracking target accounts with only-new mode, getting just the decision makers who were not there last run

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| name | title | seniority | function | company_name |
|---|---|---|---|---|
| B. W. (name masked) | Co-Founder & CEO | founder_owner | executive | Viget |
| R. M. (name masked) | Chief Financial Officer | c_suite | finance | Fueled |
| E. L. (name masked) | Vice President, Marketing | vp | marketing | Fueled |

## What it does

For teams that want decision-makers in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only decision-makers that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `decision-maker-finder.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `name, title, seniority, function, company_name, work_email`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/decision-maker-finder) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Decision Maker Finder on the Apify Store](https://apify.com/aurelix/decision-maker-finder)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Decision Maker Finder on the Apify Store](https://apify.com/aurelix/decision-maker-finder) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/decision-maker-finder/)
