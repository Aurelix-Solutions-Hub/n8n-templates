# Daily Remote Job Board Scraper API results to Google Sheets

An n8n workflow template for the [Remote Job Board Scraper API](https://apify.com/aurelix/remote-jobs-scraper) by Aurelix on the Apify Store.

**Remote OK and We Work Remotely jobs in one deduplicated list with salary, regions and tags.** Straight into your n8n workflow, with no code.

## Who it is for

- Remote job boards and newsletters pulling fresh postings with the new-jobs-only mode
- Job seekers getting new remote roles in their region sent to Slack or Google Sheets
- Recruiters and researchers tracking which remote roles and salaries are being advertised

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | company | category | employment_type | salary_min |
|---|---|---|---|---|
| AI ML Engineer | Docusketch | software-development | None | 10000 |
| RevOps Manager | ClickGUARD Inc. | management | CONTRACT | None |
| Front End Developer | Edconic | software-development | None | 80000 |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `remote-jobs-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, company, category, employment_type, locations, salary_min, salary_max, salary_currency, posted_at, source`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/remote-jobs-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Remote Job Board Scraper API on the Apify Store](https://apify.com/aurelix/remote-jobs-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Remote Job Board Scraper API on the Apify Store](https://apify.com/aurelix/remote-jobs-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/remote-jobs-scraper/)
