# Daily Wellfound Jobs API & Scraper results to Google Sheets

An n8n workflow template for the [Wellfound Jobs API & Scraper](https://apify.com/aurelix/wellfound-jobs-scraper) by Aurelix on the Apify Store.

**Wellfound startup jobs with salary and equity ranges, remote type, company stage and size.** Straight into your n8n workflow, with no code.

## Who it is for

- Job seekers tracking new startup roles with salary and equity in one sheet
- Recruiters spotting startups actively hiring engineers, designers or sales staff
- Sales teams using startup hiring as a buying signal
- Investors tracking hiring and pay bands by stage, role and city
- Job boards and newsletters adding fresh startup jobs

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company | title | company_stage | company_size | workplace_type |
|---|---|---|---|---|
| Agave API | Software Engineer | Early Stage | 11-50 | onsite |
| Chalk | Software Engineer | Early Stage | 51-200 | onsite |
| Modern Treasury | Software Engineer - Infrastructure  | Growth Stage | 51-200 | remote |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `wellfound-jobs-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company, title, company_stage, company_size, locations, workplace_type, salary_text, equity_max_pct`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/wellfound-jobs-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Wellfound Jobs API & Scraper on the Apify Store](https://apify.com/aurelix/wellfound-jobs-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Wellfound Jobs API & Scraper on the Apify Store](https://apify.com/aurelix/wellfound-jobs-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/wellfound-jobs-scraper/)
