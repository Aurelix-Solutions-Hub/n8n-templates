# Daily Naukri Jobs Scraper results to Google Sheets

An n8n workflow template for the [Naukri Jobs Scraper](https://apify.com/aurelix/naukri-jobs-scraper) by Aurelix on the Apify Store.

**Naukri.com jobs from all of India with salary in rupees, experience, skills and posted date, optional full description.** Straight into your n8n workflow, with no code.

## Who it is for

- Recruiters and staffing agencies in India tracking new openings for their clients' roles
- Job boards and aggregators adding Naukri postings with salary, experience and skills
- HR and compensation analysts comparing disclosed salary bands by role, city and experience
- Sales teams finding Indian companies that are hiring for a role their product supports (company names, not people)
- Researchers and ed-tech teams tracking demand for skills such as Python, SAP, Tally or nursing across Indian cities

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | company | location | experience_text | salary_min |
|---|---|---|---|---|
| PTP Team Member | Gratitude India | Kolkata, Bidhannagar, Asansol | 2-7 Yrs | 400000 |
| Graduate Engineer Trainee, Mechanical | Bhairavi Semiconductors Llp | Ahmedabad | 0-1 Yrs | 400000 |
| Fire & Safety Engineer (BESS Audits) | Bhairavi Semiconductors Llp | Ahmedabad | 3-6 Yrs | 500000 |

## What it does

For teams that want jobs in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only jobs that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `naukri-jobs-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, company, location, experience_text, salary_min, salary_max, posted_date`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/naukri-jobs-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Naukri Jobs Scraper on the Apify Store](https://apify.com/aurelix/naukri-jobs-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Naukri Jobs Scraper on the Apify Store](https://apify.com/aurelix/naukri-jobs-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/naukri-jobs-scraper/)
