# Daily LinkedIn Jobs Scraper results to Google Sheets

An n8n workflow template for the [LinkedIn Jobs Scraper](https://apify.com/aurelix/linkedin-jobs) by Aurelix on the Apify Store.

**Public LinkedIn job postings by keyword and country: title, company, location, seniority, job type, salary text, description.** Straight into your n8n workflow, with no code.

## Who it is for

- Recruiters and staffing agencies tracking new roles in one country
- Job boards and newsletters backfilling fresh postings with the new-jobs-only mode
- Market researchers measuring hiring demand by title, city or seniority
- Sales teams spotting companies that are hiring for a role they sell to

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | company | location | seniority | employment_type |
|---|---|---|---|---|
| Data Engineer | Samsara | Toronto, Ontario, Canada | Mid-Senior level | Full-time |
| Ingénieur principal de données | LGS, an IBM Company | Montreal, Quebec, Canada | Mid-Senior level | Full-time |
| Data Engineer (Snowflake, Azure Data… | Cognizant | Halifax, Nova Scotia, Canada | Mid-Senior level | Full-time |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `linkedin-jobs.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, company, location, posted_date, seniority, employment_type, job_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/linkedin-jobs) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [LinkedIn Jobs Scraper on the Apify Store](https://apify.com/aurelix/linkedin-jobs)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [LinkedIn Jobs Scraper on the Apify Store](https://apify.com/aurelix/linkedin-jobs) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/linkedin-jobs/)
