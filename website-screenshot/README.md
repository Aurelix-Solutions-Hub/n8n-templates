# Daily Bulk Website Screenshot Tool results to Google Sheets

An n8n workflow template for the [Bulk Website Screenshot Tool](https://apify.com/aurelix/website-screenshot) by Aurelix on the Apify Store.

**Full-page screenshots or PDFs of a list of URLs, cookie banners hidden, lazy images loaded, a public link per image.** Straight into your n8n workflow, with no code.

## Who it is for

- Marketers and agencies capturing competitor home pages, pricing pages and landing pages
- SEO and web teams archiving how pages looked before and after a redesign or release
- QA and developers checking responsive layouts on desktop, tablet and mobile in one go
- Compliance and legal teams keeping a dated visual record of public pages and terms
- Directories, link-preview and thumbnail services that need a fresh image of many sites

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| url | title | image_width | image_height | file_size_bytes |
|---|---|---|---|---|
| python.org | Welcome to Python.org | 1920 | 1080 | 143110 |
| bbc.com | BBC Home \| Breaking News, World News,… | 1920 | 1080 | 153586 |
| lemonde.fr | Le Monde in English – World news,… | 1920 | 1080 | 143091 |

## What it does

For teams that want screenshots in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only screenshots that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `website-screenshot.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `url, title, image_width, image_height, file_size_bytes, banners_hidden, changed`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/website-screenshot) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Bulk Website Screenshot Tool on the Apify Store](https://apify.com/aurelix/website-screenshot)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Bulk Website Screenshot Tool on the Apify Store](https://apify.com/aurelix/website-screenshot) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/website-screenshot/)
