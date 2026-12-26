# Daily Pinterest Scraper results to Google Sheets

An n8n workflow template for the [Pinterest Scraper](https://apify.com/aurelix/pinterest-scraper) by Aurelix on the Apify Store.

**Exports Pinterest profiles (follower count), boards and pin links with saves and links, keyword search for discovery.** Straight into your n8n workflow, with no code.

## Who it is for

- Agencies tracking a competitor's or client's Pinterest profile: follower count, new pins, saves and comments
- Brands and researchers exporting whole boards with saves, destination links and full-size images
- E-commerce teams discovering which products, domains and links are pinned for a keyword
- Analysts and AI builders collecting pin titles, descriptions and full-size images for a topic

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| source | title | domain | saves | createdAt |
|---|---|---|---|---|
| board | White Nautical Napkin Rings Sailor… | rover.ebay.com | 1021 | None |
| profile board | INFP MBTI Personality Type Fictional… | None | 2375 | None |
| profile | Can You Throw Used Batteries in the… | marthastewart.com | 2 | 2026-11-11T03:00:14Z |

## What it does

For teams that want pins in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only pins that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `pinterest-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `source, title, domain, saves, createdAt, pinnerUsername`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/pinterest-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Pinterest Scraper on the Apify Store](https://apify.com/aurelix/pinterest-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Pinterest Scraper on the Apify Store](https://apify.com/aurelix/pinterest-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/pinterest-scraper/)
