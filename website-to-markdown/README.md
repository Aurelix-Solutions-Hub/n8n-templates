# Weekly Website to Markdown API results to Google Sheets

An n8n workflow template for the [Website to Markdown API](https://apify.com/aurelix/website-to-markdown) by Aurelix on the Apify Store.

**Crawls a site and returns one row of clean main-content Markdown per page, with title, headings and links.** Straight into your n8n workflow, with no code.

## Who it is for

- AI developers loading documentation sites into a vector database for RAG
- Teams building a chatbot or support assistant on their own help center
- Researchers turning blogs and knowledge bases into clean text
- AI agents that need a site's pages as Markdown through MCP

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| url | title | word_count | language | last_modified |
|---|---|---|---|---|
| docs.apify.com/academy | Apify Academy \| Academy \| Apify… | 231 | en | 2026-11-04T01:19:44Z |
| docs.apify.com/academy/scraping-with-ai | Web scraping with AI and Apify \|… | 419 | en | 2026-11-04T01:19:43Z |
| docs.apify.com/academy/api-scraping | API scraping \| Academy \| Apify… | 889 | en | 2026-11-04T01:19:43Z |

## What it does

For teams that want pages in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the pages it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `website-to-markdown.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `url, title, word_count, language, last_modified, markdown`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/website-to-markdown) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Website to Markdown API on the Apify Store](https://apify.com/aurelix/website-to-markdown)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Website to Markdown API on the Apify Store](https://apify.com/aurelix/website-to-markdown) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/website-to-markdown/)
