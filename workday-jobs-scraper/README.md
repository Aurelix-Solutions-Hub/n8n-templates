# Daily Workday Job Postings Scraper results to Google Sheets

An n8n workflow template for the [Workday Job Postings Scraper](https://apify.com/aurelix/workday-jobs-scraper) by Aurelix on the Apify Store.

**Jobs from any Workday career site by link or company name, with full descriptions and Canadian province tags.** Straight into your n8n workflow, with no code.

## Who it is for

- Recruiters and staffing agencies tracking banks, insurers and energy companies for new openings
- Job boards adding direct-from-employer postings from large Workday employers
- Job seekers tracking new roles at specific employers in Canada
- Analysts tracking hiring by employer, location and job type

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company | title | remote | workplace_type | employment_type |
|---|---|---|---|---|
| TD Bank | Bilingual Insurance Advisor | False | onsite | FULL_TIME |
| Enbridge | Specialist II TIS Application… | True | remote | FULL_TIME |
| Thomson Reuters | Agile Delivery Lead - AI & Automation | False | hybrid | FULL_TIME |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `workday-jobs-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company, title, locations, provinces, remote, workplace_type, employment_type, posted_at`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/workday-jobs-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Workday Job Postings Scraper on the Apify Store](https://apify.com/aurelix/workday-jobs-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Workday Job Postings Scraper on the Apify Store](https://apify.com/aurelix/workday-jobs-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/workday-jobs-scraper/)
