# Daily TikTok Profile Scraper results to Google Sheets

An n8n workflow template for the [TikTok Profile Scraper](https://apify.com/aurelix/tiktok-profile-scraper) by Aurelix on the Apify Store.

**Returns TikTok profile stats (followers, likes, bio, verified) and the newest videos' views, likes, comments, shares and saves.** Straight into your n8n workflow, with no code.

## Who it is for

- Influencer marketing: vet creators by followers, likes and the engagement of their latest videos
- Agencies and brands tracking competitors' and creators' new TikToks
- Analysts building creator lists with follower counts, bios and verified badges
- Content teams finding which recent videos of an account performed best

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| username | views | likes | comments | saves |
|---|---|---|---|---|
| zachking | 476700 | 42100 | 599 | 1248 |
| nasa | 19800 | 1395 | 131 | 143 |
| khaby.lame | 1200000 | 145400 | 3348 | 7082 |

## What it does

For teams that want videos in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only videos that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tiktok-profile-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `username, created_at, views, likes, comments, saves, is_pinned, caption`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tiktok-profile-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [TikTok Profile Scraper on the Apify Store](https://apify.com/aurelix/tiktok-profile-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [TikTok Profile Scraper on the Apify Store](https://apify.com/aurelix/tiktok-profile-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tiktok-profile-scraper/)
