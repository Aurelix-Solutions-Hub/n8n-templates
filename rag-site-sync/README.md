# Daily Website to Knowledge Base Sync results to Google Sheets

An n8n workflow template for the [Website to Knowledge Base Sync](https://apify.com/aurelix/rag-site-sync) by Aurelix on the Apify Store.

**Turns a website into knowledge base chunks with stable IDs, then returns only chunks to upsert or delete.** Straight into your n8n workflow, with no code.

## Who it is for

- Keeping a RAG chatbot or support assistant in sync with a help center or documentation site
- Feeding docs to an LLM or AI agent as a knowledge base with source citations
- Vector database sync into Pinecone or Qdrant without re-embedding the whole site
- Building a website-to-knowledge-base pipeline in n8n, Make or your own code from one row per change

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| op | url | char_count | chunk_id |
|---|---|---|---|
| upsert | docs.apify.com/academy | 125 | 2f2b178a-262e-52a2-8e63-40fe11712104 |
| upsert | docs.apify.com/academy | 174 | e7b0e55b-909b-5bdf-824a-d81f49cdfe9f |
| upsert | docs.apify.com/academy | 192 | 3fa16237-c166-577f-9709-514f29e55a77 |

## What it does

For teams that want changed chunks in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only changed chunks that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `rag-site-sync.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `op, url, heading_path, char_count, chunk_id`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/rag-site-sync) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Website to Knowledge Base Sync on the Apify Store](https://apify.com/aurelix/rag-site-sync)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Website to Knowledge Base Sync on the Apify Store](https://apify.com/aurelix/rag-site-sync) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/rag-site-sync/)
