# Daily USPTO Trademark API results to Google Sheets

An n8n workflow template for the [USPTO Trademark API](https://apify.com/aurelix/uspto-trademark-search) by Aurelix on the Apify Store.

**US trademark search and tracking from USPTO: mark, owner or number lookups, new filings, owner, attorney, goods.** Straight into your n8n workflow, with no code.

## Who it is for

- Trademark attorneys and paralegals running clearance searches and tracking clients' marks for confusingly similar new filings
- Brand-protection teams tracking a competitor's new applications and abandoned marks by owner name
- Print-on-demand and Amazon sellers checking whether a phrase is a live trademark in their class before listing
- Law-firm business development reviewing new filings in a class, with the owner and whether an attorney is listed
- AI agents and apps that need structured US trademark records by name, owner or number

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| mark | serial_number | status_description | owner_name |
|---|---|---|---|
| STAR WARS | 85170658 | CANCELLED - SECTION 8 | Lucasfilm LTD. LLC |
| STAR WARS | 77242000 | REGISTERED AND RENEWED | Lucasfilm Ltd. LLC |
| STAR WARS | 77066524 | REGISTERED AND RENEWED | Lucasfilm Entertainment Company Ltd. LLC |

## What it does

For teams that want records in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only records that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `uspto-trademark-search.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `mark, serial_number, status_description, filing_date, international_classes, owner_name`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/uspto-trademark-search) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [USPTO Trademark API on the Apify Store](https://apify.com/aurelix/uspto-trademark-search)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [USPTO Trademark API on the Apify Store](https://apify.com/aurelix/uspto-trademark-search) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/uspto-trademark-search/)
