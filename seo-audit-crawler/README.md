# Weekly Broken Link Crawler & SEO Audit results to Google Sheets

An n8n workflow template for the [Broken Link Crawler & SEO Audit](https://apify.com/aurelix/seo-audit-crawler) by Aurelix on the Apify Store.

**Audits a whole site: one row per page with SEO checks and broken links, plus a ranked issues summary.** Straight into your n8n workflow, with no code.

## Who it is for

- SEO agencies running a technical audit before a client pitch
- Site owners rerunning a check for broken links and new 404s
- Developers checking redirects, canonicals and noindex after a migration
- Content teams finding missing titles, meta descriptions and H1s

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| url | status_code | title_length | meta_description_length | h1_count |
|---|---|---|---|---|
| docs.apify.com | 200 | 19 | 0 | 1 |
| docs.apify.com/academy/advanced-web-sc… | 200 | 53 | 163 | 1 |
| docs.apify.com/academy/anti-scraping/m… | 200 | 66 | 62 | 1 |

## What it does

For teams that want pages in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the pages it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `seo-audit-crawler.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `url, status_code, title_length, meta_description_length, h1_count, word_count, broken_links_count, images_missing_alt_count, response_time_ms, issues`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/seo-audit-crawler) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Broken Link Crawler & SEO Audit on the Apify Store](https://apify.com/aurelix/seo-audit-crawler)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Broken Link Crawler & SEO Audit on the Apify Store](https://apify.com/aurelix/seo-audit-crawler) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/seo-audit-crawler/)
