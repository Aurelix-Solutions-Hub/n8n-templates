# Daily YouTube Transcript Scraper results to Google Sheets

An n8n workflow template for the [YouTube Transcript Scraper](https://apify.com/aurelix/youtube-transcript-scraper) by Aurelix on the Apify Store.

**Returns YouTube video transcripts as text, timed segments and AI chunks, from videos, channels, playlists or searches.** Straight into your n8n workflow, with no code.

## Who it is for

- AI developers loading a channel's videos into a vector database for RAG
- Researchers and analysts mining talks, lectures and interviews as text
- Marketers and SEO writers turning videos into articles, summaries and quotes
- AI agents that need a video's transcript through MCP
- Content and research teams on repeat runs with only-new mode, getting just the channel videos earlier runs did not return

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | channel_name | language | is_auto_generated | word_count |
|---|---|---|---|---|
| Rick Astley - Never Gonna Give You Up… | Rick Astley | en | False | 487 |
| PSY - GANGNAM STYLE(강남스타일) M/V | officialpsy | ko | True | 194 |
| Fiber Optics are so much cooler than… | Veritasium | en | False | 6412 |

## What it does

For teams that want videos in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only videos that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `youtube-transcript-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, channel_name, published_at, language, is_auto_generated, word_count, transcript_text`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/youtube-transcript-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [YouTube Transcript Scraper on the Apify Store](https://apify.com/aurelix/youtube-transcript-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [YouTube Transcript Scraper on the Apify Store](https://apify.com/aurelix/youtube-transcript-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/youtube-transcript-scraper/)
