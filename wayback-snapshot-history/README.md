# Daily Wayback Machine Snapshots API results to Google Sheets

An n8n workflow template for the [Wayback Machine Snapshots API](https://apify.com/aurelix/wayback-snapshot-history) by Aurelix on the Apify Store.

**Archive.org snapshot history of any page or site: capture dates, status, content type and archive links, or the capture closest to a date.** Straight into your n8n workflow, with no code.

## Who it is for

- SEO and domain research: when a site or page was first and last archived, and how often
- Due diligence on a domain before buying it: its archived history and past status codes
- Legal, compliance and journalism research: dated archive links for what a page showed
- Content audits: every archived URL under a path, with dates, to find old pages
- AI agents and research pipelines that need dated archive links for a list of sites

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| url | status_code | archive_url |
|---|---|---|
| apify.com | 200 | web.archive.org/web/20240106234848/api… |
| apify.com | 200 | web.archive.org/web/20240601223116/api… |
| apify.com | 200 | web.archive.org/web/20241102030316/api… |

## What it does

For teams that want snapshots in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only snapshots that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `wayback-snapshot-history.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `url, captured_at, status_code, archive_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/wayback-snapshot-history) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Wayback Machine Snapshots API on the Apify Store](https://apify.com/aurelix/wayback-snapshot-history)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Wayback Machine Snapshots API on the Apify Store](https://apify.com/aurelix/wayback-snapshot-history) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/wayback-snapshot-history/)
