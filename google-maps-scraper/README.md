# Daily Google Maps business leads to Google Sheets

An n8n workflow template for the [Google Maps Scraper](https://apify.com/aurelix/google-maps-scraper) by Aurelix on the Apify Store.

**Local business lists from Google Maps: phones, websites, ratings, hours, coordinates, optional website emails and socials.** Straight into your n8n workflow, with no code.

## Who it is for

- Agencies and B2B sellers building local lead lists by trade and city
- Franchise and retail teams mapping competitors and locations in a market
- Local SEO consultants comparing ratings, review counts and categories in an area
- Data teams adding coordinates, hours and place IDs to store or prospect lists
- Sales teams on repeat runs with only-new mode, getting just the businesses earlier runs did not return

## Why use it

No code. Pay per result. Free Apify credit to try. Export to CSV, Excel, JSON, Google Sheets or the API.

## Sample output

Real rows from a run of the Actor:

| name | category | phone | website | address |
|---|---|---|---|---|
| Downtown Dental - Calgary | Dentist | +14032641736 | downtowndentist.ca | 215 9 Ave SW #150, Calgary, AB T2P… |
| ATX Family Dental | Dentist | +15127173147 | atxfamilydental.com | 1700 S 1st St, Austin, TX 78704 |
| Calgary Roofing Pro | Roofing contractor | +15879692720 | calgaryroofingpro.ca | 3016 Morley Trail NW, Calgary, AB T2M… |

## What it does

For agencies, freelancers and B2B sales teams building local lead lists. Every day at 07:00, the workflow searches Google Maps for a business type in your cities and writes only businesses not returned before (name, phone, website, address, rating) to a Google Sheet, one row per business.

Nodes: Schedule Trigger > Set search > Apify (Run an Actor and Get Dataset) > Code > Google Sheets.

## Setup

1. In n8n, open a new workflow, choose **Import from File** and pick `google-maps-scraper.json` (or paste the JSON onto the canvas).
2. Install the **Apify** node (verified community node: on n8n Cloud search *Apify* in the nodes panel and click Install; self-hosted: Settings > Community nodes > `@apify/n8n-nodes-apify`). Create an **Apify API** credential with your API token (Apify Console > Settings > API & Integrations) and select it on the Apify node. Tested with `@apify/n8n-nodes-apify` 0.9.0 on n8n 2.46; install guide: https://docs.apify.com/platform/integrations/n8n
3. Create a **Google Sheets OAuth2** credential and select it on **Append rows to sheet**. Make a sheet tab (name in the Set node) whose header row is the column list in the Deliver note.
4. Open **Set search** and change the values: what to search, the Google Sheets target, and `maxChargeUsd`, the most one run may cost.
5. Run once by hand, check the result, then activate.

Deliver note / sheet header row: `scraped_at, name, category, phone, website, address, city, rating, review_count, google_maps_url, place_id`.

Needs an Apify account (Apify bills the Actor's results to it) and the Apify community node. Runs that fail or hit `maxChargeUsd` stop the workflow at the Apify node; check the run in Apify Console.

## Cost per run

About $0.018 per run at most on Apify's free plan for 20 places (one search term, one city): $0.85 per 1,000 places plus a $0.001 start fee. Runs that find nothing new cost only the start fee. Apify's free plan includes $5 of usage a month. `maxChargeUsd` caps every run. Check the [Store page](https://apify.com/aurelix/google-maps-scraper) for current prices.

## Change it

Set `enrichWebsiteContacts: true` in the Apify node's JSON to add emails and social profiles read from each business's own website (charged only when found). Add cities to `locations` to cover a region in one run.

## Links

- Actor: [Google Maps Scraper on the Apify Store](https://apify.com/aurelix/google-maps-scraper)
- Apify node for n8n: `@apify/n8n-nodes-apify`

## Try it free on Apify

**Try it free on Apify:** [Google Maps Scraper on the Apify Store](https://apify.com/aurelix/google-maps-scraper) · [pricing, examples and FAQ on our site](https://aurelix-dko.pages.dev/tools/google-maps-scraper/)
