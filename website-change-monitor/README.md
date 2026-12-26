# Weekly Website Change Tracker results to Google Sheets

An n8n workflow template for the [Website Change Tracker](https://apify.com/aurelix/website-change-monitor) by Aurelix on the Apify Store.

**Re-checks a site and returns only added, changed and deleted pages, with chunks to upsert and IDs to delete.** Straight into your n8n workflow, with no code.

## Who it is for

- Keeping a RAG chatbot or support assistant in sync with a help center or documentation site
- Updating only changed embeddings in Pinecone, Qdrant, Weaviate, Chroma or pgvector on each run
- Feeding AI agents a 'what changed in these docs' digest with source citations
- Tracking competitor docs, policy or pricing pages for real content changes, without boilerplate noise

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| change | url | title | upsert_count | delete_count |
|---|---|---|---|---|
| added | docs.apify.com/academy | Apify Academy \| Academy \| Apify… | 9 | 0 |
| added | docs.apify.com/academy/advanced-web-sc… | Advanced web scraping \| Academy \|… | 3 | 0 |
| added | docs.apify.com/academy/tutorials | What's this section? \| Academy \|… | 1 | 0 |

## What it does

For teams that want changed pages in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the changed pages it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `website-change-monitor.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `change, url, title, upsert_count, delete_count, unchanged_chunk_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/website-change-monitor) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Website Change Tracker on the Apify Store](https://apify.com/aurelix/website-change-monitor)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Website Change Tracker on the Apify Store](https://apify.com/aurelix/website-change-monitor) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/website-change-monitor/)
