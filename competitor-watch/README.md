# Weekly Competitor Tracker results to Google Sheets

An n8n workflow template for the [Competitor Tracker](https://apify.com/aurelix/competitor-watch) by Aurelix on the Apify Store.

**One report per competitor with only what is new: Meta, TikTok and Google ads, page changes, Shopify products and prices, jobs.** Straight into your n8n workflow, with no code.

## Who it is for

- Marketing agencies: a competitor digest per client, one state key per client, posted to the client's Slack channel
- E-commerce and DTC brands: see the day a rival launches a product, cuts a price or starts a sale on its home page
- Performance marketers: a running swipe file of competitors' new Meta, TikTok and Google ad creatives with links to each ad
- Product marketing and sales enablement: know when a competitor edits its pricing or features page
- Founders and investors: one view of what competitors ship, advertise and hire for

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| competitor | source | change | title | summary |
|---|---|---|---|---|
| Allbirds | meta_ads | new_ad | Black Friday: Men's Sale | The Golf Dasher is on sale for Black… |
| Allbirds | meta_ads | new_ad | Wool Cruiser Waterproof | The rainy day shoe, done right. Wool… |

## What it does

For teams that want competitor checks in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the competitor checks it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `competitor-watch.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `competitor, summary`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/competitor-watch) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Competitor Tracker on the Apify Store](https://apify.com/aurelix/competitor-watch)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Competitor Tracker on the Apify Store](https://apify.com/aurelix/competitor-watch) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/competitor-watch/)
