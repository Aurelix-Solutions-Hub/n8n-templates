# Daily Threads Search Scraper results to Google Sheets

An n8n workflow template for the [Threads Search Scraper](https://apify.com/aurelix/threads-scraper) by Aurelix on the Apify Store.

**Returns public Threads posts from keyword and #hashtag searches, @profiles and post links, with engagement counts and media.** Straight into your n8n workflow, with no code.

## Who it is for

- Brand and product teams tracking what people say about them on Threads
- Marketers and agencies researching trends, hashtags and top posts in their niche
- Creator and influencer research: latest posts and engagement of a list of accounts
- Analysts and journalists tracking reactions to news, launches and public figures

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| author_username | like_count | reply_count | repost_count | media_type |
|---|---|---|---|---|
| nasa | 2318 | 158 | 204 | video |
| nasa | 1832 | 63 | 114 | image |
| natgeo | 123 | 5 | 5 | image |

## What it does

For teams that want posts in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only posts that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `threads-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `author_username, published_at, like_count, reply_count, repost_count, media_type, text`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/threads-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Threads Search Scraper on the Apify Store](https://apify.com/aurelix/threads-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Threads Search Scraper on the Apify Store](https://apify.com/aurelix/threads-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/threads-scraper/)
