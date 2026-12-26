# Daily Bulk TikTok Transcripts Scraper results to Google Sheets

An n8n workflow template for the [Bulk TikTok Transcripts Scraper](https://apify.com/aurelix/tiktok-transcript-scraper) by Aurelix on the Apify Store.

**Returns TikTok video transcripts as text, timed segments and SRT, from video links or @profiles' latest videos.** Straight into your n8n workflow, with no code.

## Who it is for

- AI developers feeding creators' videos into RAG, summaries or classification
- Marketers and agencies tracking what competitors and creators say
- Researchers and journalists searching what was said in TikTok news and politics clips
- Content teams turning TikToks into blog posts, captions, quotes and subtitles

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| author_username | duration_seconds | view_count | language | is_auto_generated |
|---|---|---|---|---|
| vicky.owens | 77 | 211800 | en | False |
| bbcnews | 65 | 30700 | en | True |
| hubermanlab | 75 | 579500 | en | True |

## What it does

For teams that want videos in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only videos that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `tiktok-transcript-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `author_username, published_date, duration_seconds, view_count, language, is_auto_generated, transcript_text`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/tiktok-transcript-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Bulk TikTok Transcripts Scraper on the Apify Store](https://apify.com/aurelix/tiktok-transcript-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Bulk TikTok Transcripts Scraper on the Apify Store](https://apify.com/aurelix/tiktok-transcript-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/tiktok-transcript-scraper/)
