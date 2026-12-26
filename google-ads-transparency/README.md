# Daily Google Ads Transparency Scraper results to Google Sheets

An n8n workflow template for the [Google Ads Transparency Scraper](https://apify.com/aurelix/google-ads-transparency) by Aurelix on the Apify Store.

**Every Google Search, YouTube and Shopping ad an advertiser or domain runs, with format, countries and dates shown.** Straight into your n8n workflow, with no code.

## Who it is for

- Marketers and agencies auditing a competitor's Search, YouTube and Shopping ads
- Brands tracking rivals for new creatives, getting only new ads on each run
- Media buyers checking how long competitor ads have run and in which countries
- Sales teams finding businesses that advertise on Google in a given country

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| advertiser_name | format | first_shown | last_shown | days_shown |
|---|---|---|---|---|
| Nike, Inc. | video | 2026-07-07T14:21:15Z | 2026-11-12T17:18:24Z | 113 |
| Canva, Pty Ltd | image | 2026-11-10T06:11:39Z | 2026-11-12T18:38:10Z | 4 |
| Hubspot, Inc. | text | 2025-06-20T23:45:15Z | 2026-11-12T18:49:13Z | 399 |

## What it does

For teams that want ads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only ads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `google-ads-transparency.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `advertiser_name, format, first_shown, last_shown, days_shown, regions, image_url, video_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/google-ads-transparency) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Google Ads Transparency Scraper on the Apify Store](https://apify.com/aurelix/google-ads-transparency)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Google Ads Transparency Scraper on the Apify Store](https://apify.com/aurelix/google-ads-transparency) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/google-ads-transparency/)
