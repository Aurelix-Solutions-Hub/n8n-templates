# Daily TikTok Ads Library API results to Google Sheets

An n8n workflow template for the [TikTok Ads Library API](https://apify.com/aurelix/tiktok-ads-library-scraper) by Aurelix on the Apify Store.

**TikTok Ads Library ads for Europe, UK, Switzerland and Turkey with reach, ad text, creatives and, when TikTok shows it, targeting.** Straight into your n8n workflow, with no code.

## Who it is for

- Marketers and agencies studying competitors' TikTok ads in Europe
- E-commerce brands tracking which products rivals push on TikTok, with the new-ads feed
- Media buyers benchmarking reach, audiences and objectives by country
- Sales teams finding businesses that actively advertise on TikTok

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| advertiser_name | ad_text | first_shown | last_shown | unique_users_seen |
|---|---|---|---|---|
| Birkenstock Europe GmbH | Vos chaussures d’automne | 2026-10-11T00:00:00Z | 2026-11-03T00:00:00Z | 100K-200K |
| CAVAL | Recherche : chaussures qui durent… | 2026-09-29T00:00:00Z | 2026-11-03T00:00:00Z | 1K-10K |
| Doufik | Meubles à chaussures de 12 paires en… | 2026-10-13T00:00:00Z | 2026-10-13T00:00:00Z | 0-1K |

## What it does

For teams that want ads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only ads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tiktok-ads-library-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `advertiser_name, ad_text, first_shown, last_shown, unique_users_seen, objective, landing_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tiktok-ads-library-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [TikTok Ads Library API on the Apify Store](https://apify.com/aurelix/tiktok-ads-library-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [TikTok Ads Library API on the Apify Store](https://apify.com/aurelix/tiktok-ads-library-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tiktok-ads-library-scraper/)
