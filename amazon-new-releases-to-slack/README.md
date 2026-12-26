# New Amazon releases to Slack every morning

An n8n workflow template for the [Amazon Best Sellers Scraper](https://apify.com/aurelix/amazon-best-sellers) by Aurelix on the Apify Store.

**Amazon Best Sellers and New Releases top 100 on 10 marketplaces: rank, ASIN, price, rating, rank change.** Straight into your n8n workflow, with no code.

## Who it is for

- Amazon sellers and brands tracking their category's top 100
- Product researchers spotting new entries and fast climbers in a niche
- Dropshippers and resellers picking products with proven demand
- Analysts building a rank history with prices and review counts

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| category_name | rank | asin | title | price |
|---|---|---|---|---|
| Kitchen & Dining | 1 | B0BZYCJK89 | Owala FreeSip Stainless Steel Water… | 29.99 |
| Kitchen & Dining | 2 | B07YP2VH4B | KitchenAid Classic Multifunction Can… | 15.99 |
| Pet Supplies | 2 | B0H8HDKGKQ | OIRLVCE 24Rolls 360 Dog Poop… | 10.99 |

## What it does

For product researchers, sellers and buyers watching new products in a category. Every day at 07:00, the workflow reads Amazon's New Releases list for your categories and posts only the products that joined it since the last run (rank, title, price, rating, link) to Slack; nothing is posted when nothing is new.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Slack.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `amazon-new-releases-to-slack.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Slack** credential for a bot with `chat:write`, invite the bot to the channel set in the Set node, and select it on **Post to Slack**.
4. Open **Set search** and change the values: what to search, the Slack target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.075 per run at most on Apify's free plan for up to 100 products on the first run: $0.55 per 1,000 products plus a $0.02 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/amazon-best-sellers) for current prices.

## Change it

The first run posts the whole list once; later runs post only newcomers. Add categories, or change `amazonDomain` for another marketplace.

## Links

- Actor: [Amazon Best Sellers Scraper on the Apify Store](https://apify.com/aurelix/amazon-best-sellers)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Amazon Best Sellers Scraper on the Apify Store](https://apify.com/aurelix/amazon-best-sellers) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/amazon-best-sellers/)
