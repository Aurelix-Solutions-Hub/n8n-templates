# Weekly PDF Table Extraction & PDF to Markdown OCR results to Google Sheets

An n8n workflow template for the [PDF Table Extraction & PDF to Markdown OCR](https://apify.com/aurelix/pdf-to-markdown) by Aurelix on the Apify Store.

**Turns linked PDF and Word files into Markdown per page, with tables as JSON rows, RAG chunks and OCR.** Straight into your n8n workflow, with no code.

## Who it is for

- AI developers loading reports, manuals and papers into a RAG pipeline
- Analysts pulling tables out of statistical releases and annual reports
- Teams digitising scanned letters and forms with OCR
- AI agents that need a document's text and tables through MCP

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| file_name | page | pages_total | title | word_count |
|---|---|---|---|---|
| 1706.03762 | 1 | 15 | Attention Is All You Need | 392 |
| 1706.03762 | 2 | 15 | None | 637 |
| empsit.pdf | 8 | 39 | The Employment Situation - September… | 967 |

## What it does

For teams that want pages in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the pages it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `pdf-to-markdown.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `file_name, page, pages_total, title, word_count, ocr, markdown`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/pdf-to-markdown) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [PDF Table Extraction & PDF to Markdown OCR on the Apify Store](https://apify.com/aurelix/pdf-to-markdown)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [PDF Table Extraction & PDF to Markdown OCR on the Apify Store](https://apify.com/aurelix/pdf-to-markdown) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/pdf-to-markdown/)
