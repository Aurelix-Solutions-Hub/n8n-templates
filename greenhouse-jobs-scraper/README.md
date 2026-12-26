# Daily Career Site Jobs Search results to Google Sheets

An n8n workflow template for the [Career Site Jobs Search](https://apify.com/aurelix/greenhouse-jobs-scraper) by Aurelix on the Apify Store.

**Search job titles across 7,500+ company career boards on Greenhouse, Lever and Ashby, with the real company name, location and salary.** Straight into your n8n workflow, with no code.

## Who it is for

- Job boards and aggregators filling a niche (role, city or remote) with direct-from-employer postings
- Recruiters and sourcers finding which companies are hiring for a role right now
- Job seekers and career newsletters collecting fresh roles by title and location
- HR and market analysts comparing salary bands and hiring by company and city

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company | title | remote | employment_type | salary_min |
|---|---|---|---|---|
| Motive | Senior Data Engineer | True | FULL_TIME | 150000 |
| Xona Space Systems | Sr. Data Engineer | False | FULL_TIME | 140000 |
| Agility Robotics | Senior Data Engineer, Data Analytics | True | None | 175000 |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `greenhouse-jobs-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company, title, locations, provinces, remote, employment_type, salary_min, salary_max, salary_currency, posted_at, ats`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/greenhouse-jobs-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Career Site Jobs Search on the Apify Store](https://apify.com/aurelix/greenhouse-jobs-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Career Site Jobs Search on the Apify Store](https://apify.com/aurelix/greenhouse-jobs-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/greenhouse-jobs-scraper/)
