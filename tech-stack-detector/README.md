# Weekly Tech Stack API results to Google Sheets

An n8n workflow template for the [Tech Stack API](https://apify.com/aurelix/tech-stack-detector) by Aurelix on the Apify Store.

**CMS, e-commerce platform, analytics, ad pixels, chat, CDN and email provider for each domain you enter.** Straight into your n8n workflow, with no code.

## Who it is for

- Sales teams finding Shopify, WooCommerce or HubSpot users to prospect
- Agencies qualifying leads by CMS, ad pixels and analytics before a pitch
- SaaS and email vendors segmenting accounts by Google Workspace or Microsoft 365
- Market researchers measuring technology adoption across a list of sites

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| domain | email_provider |
|---|---|
| allbirds.com | Microsoft 365 |
| webflow.com | Google Workspace |
| wordpress.org | None |

## What it does

For teams that want domains in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the domains it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tech-stack-detector.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `domain, cms, ecommerce, analytics, advertising, chat, email_provider, dns_provider`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tech-stack-detector) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Tech Stack API on the Apify Store](https://apify.com/aurelix/tech-stack-detector)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Tech Stack API on the Apify Store](https://apify.com/aurelix/tech-stack-detector) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tech-stack-detector/)
