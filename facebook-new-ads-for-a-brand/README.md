# New Facebook ads for a brand, posted to Slack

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

For marketers and agencies who want to know the day a brand starts a new ad. Every day at 07:00, the workflow searches the Facebook Ad Library for a brand's name or page ID with new-ads mode on, and posts each ad the brand started since the last run (page, headline, start date, platforms, landing page, Ad Library link) to Slack; nothing is posted when there are no new ads.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Slack.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `facebook-new-ads-for-a-brand.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Slack** credential for a bot with `chat:write`, invite the bot to the channel set in the Set node, and select it on **Post to Slack**.
4. Open **Set search** and change the values: what to search, the Slack target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.037 per run at most on Apify's free plan for up to 50 ads (the first run returns all active ads): $0.70 per 1,000 ads plus a $0.0025 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/facebook-ad-library-scraper) for current prices.

## Change it

Use the brand's Facebook page ID (from its Ad Library URL) in `brand` for an exact match instead of a keyword, or set `country` to a two-letter code.

## Links

- Actor: [Facebook Ad Library Scraper on the Apify Store](https://apify.com/aurelix/facebook-ad-library-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Facebook Ad Library Scraper on the Apify Store](https://apify.com/aurelix/facebook-ad-library-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/facebook-ad-library-scraper/)
