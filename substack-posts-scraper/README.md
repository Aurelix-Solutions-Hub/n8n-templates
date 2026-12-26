# Daily Substack Posts Scraper & API results to Google Sheets

An n8n workflow template for the [Substack Posts Scraper & API](https://apify.com/aurelix/substack-posts-scraper) by Aurelix on the Apify Store.

**Posts of any Substack publication or keyword search, full archive, likes, comments and free-post text.** Straight into your n8n workflow, with no code.

## Who it is for

- Newsletter sponsors and agencies comparing publications by posting cadence, likes, comments and restacks
- Content and research teams reading many newsletters as one dataset
- Analysts and journalists building a dataset of a publication's archive: topics, word counts, free vs paid mix
- Writers benchmarking their own newsletter against peers in their niche
- Founders and marketers finding who writes about their market with a keyword search across Substack

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| title | publication_name | audience | word_count | likes |
|---|---|---|---|---|
| 🎙️ How I AI: Grok vs. Dot vs. Muse… | Lenny's Newsletter | everyone | 1337 | 220 |
| Open Thread 458 | Astral Codex Ten | everyone | 195 | 59 |
| Rebuilding a Government for Everyone | Letters from an American | everyone | 25 | 1626 |

## What it does

For teams that want posts in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only posts that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `substack-posts-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `title, publication_name, published_at, audience, word_count, likes, comment_count, authors`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/substack-posts-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Substack Posts Scraper & API on the Apify Store](https://apify.com/aurelix/substack-posts-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Substack Posts Scraper & API on the Apify Store](https://apify.com/aurelix/substack-posts-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/substack-posts-scraper/)
