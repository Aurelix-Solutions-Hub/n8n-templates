# Weekly Career Page Jobs Scraper results to Google Sheets

An n8n workflow template for the [Career Page Jobs Scraper](https://apify.com/aurelix/hiring-signal-monitor) by Aurelix on the Apify Store.

**New, removed and reposted roles plus hiring velocity per company, from seven job-board systems including Workday.** Straight into your n8n workflow, with no code.

## Who it is for

- Sales and account teams: trigger outreach when a target account starts hiring for a team you sell to
- Recruiters and agencies: see which clients and competitors open, close or keep reposting roles
- Investors and analysts: track hiring velocity and acceleration across a portfolio or a sector
- Competitive intelligence: spot new departments, locations and senior hires at competitors early
- Job seekers: a digest of new roles at the companies they care about

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company | ats | open_roles | new_roles | removed_roles |
|---|---|---|---|---|
| Anthropic | greenhouse | 681 | 0 | 0 |
| Ramp | ashby | 169 | 0 | 0 |
| Salesforce | workday | 1550 | 0 | 0 |

## What it does

For teams that want company checks in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the company checks it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `hiring-signal-monitor.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company, ats, open_roles, new_roles, removed_roles, reposted_roles, net_change, new_roles_7d, new_roles_30d`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/hiring-signal-monitor) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Career Page Jobs Scraper on the Apify Store](https://apify.com/aurelix/hiring-signal-monitor)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Career Page Jobs Scraper on the Apify Store](https://apify.com/aurelix/hiring-signal-monitor) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/hiring-signal-monitor/)
