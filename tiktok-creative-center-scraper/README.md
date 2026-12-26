# Daily TikTok Creative Center Scraper results to Google Sheets

An n8n workflow template for the [TikTok Creative Center Scraper](https://apify.com/aurelix/tiktok-creative-center-scraper) by Aurelix on the Apify Store.

**TikTok Creative Center Top Ads with CTR, likes, budget level, objective, industry and video links for 28 countries.** Straight into your n8n workflow, with no code.

## Who it is for

- Media buyers and agencies finding winning TikTok ad creatives by country and industry
- E-commerce and app marketers benchmarking CTR, likes and budget of top ads in their category
- Creative teams building swipe files of top-performing TikTok videos, refreshed on each run
- Sales teams finding brands that spend on TikTok ads in a given country

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| rank | brand_name | ad_title | industry | objective |
|---|---|---|---|---|
| 4 | arc & thread | Designed for modern lifestyle, with a… | Women's Clothing | Conversions |
| 6 | beckhaverhill | Riverside apartment living with… | Real Estate & Home Rentals | Reach |
| 11 | XMARTIALGEAR | Black Friday Sale: Exclusive Deals… | Sports & Outdoor | Conversions |

## What it does

For teams that want ads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only ads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tiktok-creative-center-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `rank, brand_name, ad_title, industry, objective, ctr_label, likes, budget_level`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tiktok-creative-center-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [TikTok Creative Center Scraper on the Apify Store](https://apify.com/aurelix/tiktok-creative-center-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [TikTok Creative Center Scraper on the Apify Store](https://apify.com/aurelix/tiktok-creative-center-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tiktok-creative-center-scraper/)
