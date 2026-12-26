# Monthly Job Bank Canada postings for a trade to Slack

An n8n workflow template for the [Job Bank Canada Scraper](https://apify.com/aurelix/job-bank-canada-scraper) by Aurelix on the Apify Store.

**Official Job Bank Canada postings by month: NOC codes, NAICS industry, wages, hours and location.** Straight into your n8n workflow, with no code.

## Who it is for

- Labour-market researchers measuring demand by occupation, region and month
- HR and compensation teams benchmarking posted wages by NOC code and province
- Immigration consultants and economic developers tracking which occupations employers advertise where
- Data teams loading a monthly feed of Canadian job postings into a warehouse

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | noc_code | location | salary_min | salary_max |
|---|---|---|---|---|
| grill cook | 63200 | Shelburne, ON | 20 | 25 |
| licensed cook | 63200 | AB | 15 | 17.5 |
| general director - non-profit… | 00013 | BC | 100000 | 120000 |

## What it does

For recruiters, staffing agencies and training providers in Canada. On the 5th of each month at 08:00, the workflow reads the newest monthly Job Bank Canada open-data file, keeps postings in your provinces whose title matches your keywords and that were not returned before, and posts them to Slack (title, location, wage, employment type).

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Slack.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `job-bank-canada-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Slack** credential for a bot with `chat:write`, invite the bot to the channel set in the Set node, and select it on **Post to Slack**.
4. Open **Set search** and change the values: what to search, the Slack target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.013 per run at most on Apify's free plan for 25 jobs: $0.50 per 1,000 jobs plus a $0.0005 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/job-bank-canada-scraper) for current prices.

## Change it

Filter by `nocCodes` or `cities` in the Apify node's JSON, raise `maxResults`, or swap Slack for Google Sheets to build a hiring list.

## Links

- Actor: [Job Bank Canada Scraper on the Apify Store](https://apify.com/aurelix/job-bank-canada-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Job Bank Canada Scraper on the Apify Store](https://apify.com/aurelix/job-bank-canada-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/job-bank-canada-scraper/)
