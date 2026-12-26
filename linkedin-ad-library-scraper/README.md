# Daily LinkedIn Ad Library Scraper & API results to Google Sheets

An n8n workflow template for the [LinkedIn Ad Library Scraper & API](https://apify.com/aurelix/linkedin-ad-library-scraper) by Aurelix on the Apify Store.

**LinkedIn Ad Library ads by company or keyword: text, images, impressions, country split and targeting.** Straight into your n8n workflow, with no code.

## Who it is for

- B2B marketers checking which LinkedIn ads competitors run, in which formats and with which offers
- Agencies building ad swipe files and creative research for clients
- Founders and product marketers tracking how a rival positions a launch on LinkedIn
- Analysts measuring impressions by country and targeting choices of advertisers shown in the EU

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| advertiser_name | format | headline | impressions | landing_url |
|---|---|---|---|---|
| Salesforce | Single Image Ad | Augment Your Workflows with Prompt… | 1k-5k | salesforce.com/agentforce/resources/pr… |
| Rippling | Single Image Ad | See Rippling and Get AirPods On Us! | < 1k | rippling.com/en-GB |
| HubSpot | Single Image Ad | 3 agents IA, 1 campagne. On vous… | 30k-50k | offers.hubspot.fr/demo-en-direct-marke… |

## What it does

For teams that want ads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only ads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `linkedin-ad-library-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `advertiser_name, format, headline, impressions, first_shown, landing_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/linkedin-ad-library-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [LinkedIn Ad Library Scraper & API on the Apify Store](https://apify.com/aurelix/linkedin-ad-library-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [LinkedIn Ad Library Scraper & API on the Apify Store](https://apify.com/aurelix/linkedin-ad-library-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/linkedin-ad-library-scraper/)
