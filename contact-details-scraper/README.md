# Weekly Contact Details Scraper results to Google Sheets

An n8n workflow template for the [Contact Details Scraper](https://apify.com/aurelix/contact-details-scraper) by Aurelix on the Apify Store.

**Published company emails, phones, addresses, social pages and team members from a list of company websites.** Straight into your n8n workflow, with no code.

## Who it is for

- Sales teams turning a list of target domains into published emails, phones and addresses
- Agencies enriching a CRM export with company social pages and main phone numbers
- Lead lists from Google Maps or Yellow Pages: run each website through for published company emails
- B2B researchers seeing who a company lists on its own team and leadership pages

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| company_name | domain | primary_email | primary_phone | address |
|---|---|---|---|---|
| Lerners Lawyers | lerners.ca | london@lerners.ca | +18887421113 | 85 Dufferin Ave., Box 2335, London,… |
| Steam Whistle Brewing | steamwhistle.ca | info@steamwhistle.ca | +14163622337 | 255 Bremner Blvd., Toronto, Ontario |
| Viget | viget.com | hello@viget.com | +17038910670 | 105 West Broad Street, 4th Floor,… |

## What it does

For teams that want companies in a spreadsheet. Every Monday at 08:00, the workflow runs the Actor with your input and appends the companies it returns to a Google Sheet.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `contact-details-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `company_name, domain, primary_email, primary_phone, address, linkedin_url, people_count`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

Pay per result plus a small start fee per run, at the prices on the Store page. Check the [Store page](https://apify.com/aurelix/contact-details-scraper) for current prices.

## Change it

Change `input` in **Set search**: it is the same JSON as the Actor's Input tab on the Store page. Filter rows in the Code node to keep only what you need.

## Links

- Actor: [Contact Details Scraper on the Apify Store](https://apify.com/aurelix/contact-details-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Contact Details Scraper on the Apify Store](https://apify.com/aurelix/contact-details-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/contact-details-scraper/)
