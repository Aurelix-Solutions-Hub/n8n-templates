# Daily USPTO Trademark Leads results to Google Sheets

An n8n workflow template for the [USPTO Trademark Leads](https://apify.com/aurelix/uspto-pro-se-trademark-leads) by Aurelix on the Apify Store.

**New USPTO trademark applications and office actions by businesses with no attorney of record.** Straight into your n8n workflow, with no code.

## Who it is for

- Trademark attorneys finding businesses that filed on their own and may need help with an office action
- Trademark filing services and paralegal firms building outreach lists of new self-filed brands
- IP law firms tracking self-filed applications in the classes they specialise in, such as software or clothing
- B2B sellers reaching new brands at launch: branding, packaging, e-commerce and marketing agencies

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| mark | serial_number | lead_type | owner_name | owner_state_country |
|---|---|---|---|---|
| POTATO FARM LLC | 50264070 | new_application | Potato Farm LLC | Nevada 89410, UNITED STATES |
| AMERICAN ENERGY | 50264068 | new_application | Near Prime Technologies LLC | New York 13760, UNITED STATES |
| BUY UNLOCKED | 50230980 | office_action | LEK Telecom LLC | Colorado 80134, UNITED STATES |

## What it does

For teams that want leads in a spreadsheet. Every day at 07:00, the workflow runs the Actor with your input and appends only leads that earlier runs did not return to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `uspto-pro-se-trademark-leads.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `mark, serial_number, lead_type, filing_date, international_classes, owner_name, owner_state_country`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/uspto-pro-se-trademark-leads) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [USPTO Trademark Leads on the Apify Store](https://apify.com/aurelix/uspto-pro-se-trademark-leads)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [USPTO Trademark Leads on the Apify Store](https://apify.com/aurelix/uspto-pro-se-trademark-leads) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/uspto-pro-se-trademark-leads/)
