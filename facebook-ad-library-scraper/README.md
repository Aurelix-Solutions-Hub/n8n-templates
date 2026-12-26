# Weekly competitor ads from the Facebook Ad Library to Google Sheets

An n8n workflow template for the [Facebook Ad Library Scraper](https://apify.com/aurelix/facebook-ad-library-scraper) by Aurelix on the Apify Store.

**Facebook and Instagram business ads from the Meta Ad Library: copy, creatives, landing pages, dates, optional EU reach.** Straight into your n8n workflow, with no code.

## Who it is for

- Marketers and agencies studying competitors' ad copy and creatives
- E-commerce brands tracking which products rivals advertise, with the new-ads feed
- Copywriters collecting ad examples by keyword and country
- Sales teams finding businesses that are actively advertising

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| page_name | ad_text | is_active | display_format | link_url |
|---|---|---|---|---|
| Shopify | The Summer’24 Edition is here.… | True | DCO | http://shopify.com/editions/summer2024… |
| Intuit Mailchimp | Run an ecomm store? Our integrations… | True | DCO | mailchimp.com/landers/omnichannel-mark… |
| Perplexity AI | 20+ AI models run your Shopify store.… | True | DCO | perplexity.sng.link/A6awk/lplb?_smtype… |

## What it does

For marketers and agencies tracking competitors' Meta ads. Every Monday at 08:00, the workflow searches the Facebook Ad Library for your competitors' names or keywords and appends only ads not seen in earlier runs (page, ad text, start date, platforms, landing page, Ad Library link) to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `facebook-ad-library-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `scraped_at, page_name, ad_text, title, start_date, platforms, display_format, cta_text, link_url, ad_library_url`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.024 per run at most on Apify's free plan for 30 ads (one search): $0.70 per 1,000 ads plus a $0.003 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/facebook-ad-library-scraper) for current prices.

## Change it

Use `country: 'ALL'` for every country, `activeStatus: 'all'` in the Apify node's JSON to include stopped ads, or swap the Sheets node for Slack to get new ads as messages.

## Links

- Actor: [Facebook Ad Library Scraper on the Apify Store](https://apify.com/aurelix/facebook-ad-library-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Facebook Ad Library Scraper on the Apify Store](https://apify.com/aurelix/facebook-ad-library-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/facebook-ad-library-scraper/)
