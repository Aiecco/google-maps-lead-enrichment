# Google Maps lead enrichment · Free demo and n8n templates

[Open the browser demo](https://aiecco.github.io/google-maps-lead-enrichment/) · [Download all files](https://github.com/Aiecco/google-maps-lead-enrichment/archive/refs/heads/main.zip) · [See the sample spreadsheet](demo-results.csv)

Compare the public email addresses and booking platforms on a business website with a Google Maps export. Keep the source links, flag incomplete checks and take the results to Google Sheets.

| What you have | Where to start | Cost |
| --- | --- | --- |
| No data yet | [Explore four sample rows](https://aiecco.github.io/google-maps-lead-enrichment/#demo) | Free, no sign-in |
| Saved Aiecco results | [Review results in the browser](https://aiecco.github.io/google-maps-lead-enrichment/#demo) or use [workflow 01](01-offline-preview.json) | No API calls |
| A Compass export | Use **Prepare input** for free, then optionally run [workflow 02](02-enrich-export.json) | Live checks use Apify credits |
| A business category and a city | [Workflow 03](03-compass-to-sheets.json) | Both live services can charge |

This repository contains the client-side tools, examples and workflow templates. Fresh website checks run separately through the [Aiecco Actor](https://apify.com/aiecco/website-technology-detector). The live workflow logic was tested with simulated responses. Test a small batch before relying on your n8n and Sheets setup.

<!-- guide-index -->
## Practical guides

- [Find business emails from a Google Maps export](https://aiecco.github.io/google-maps-lead-enrichment/guides/google-maps-business-emails/)
- [Identify a restaurant’s booking platform from its website](https://aiecco.github.io/google-maps-lead-enrichment/guides/restaurant-booking-platforms/)
- [Take Google Maps leads into Google Sheets with n8n](https://aiecco.github.io/google-maps-lead-enrichment/guides/n8n-google-maps-to-google-sheets/)

<!-- /guide-index -->
## Try it offline

Start with **index.html**. Open it in your browser and choose **Download CSV** to get four sample rows. Everything on that page runs locally until you follow an external link. It includes all three workflow downloads. No account is needed for the page.

In the Canlis example, the website links to Tock. Open the booking source in the CSV to review where the evidence came from. The email and phone are fictional. The sample contains two saved site checks with illustrative listing fields and two synthetic examples showing what happens when a website is missing or fails.

## Use your own files for free

1. If you have an earlier export from [Aiecco](https://apify.com/aiecco/website-technology-detector), choose **Review results → Open JSON file**. Use the full dataset in JSON array format with all fields. A filtered view may omit required fields.
2. Download the CSV and import it into a fresh Google Sheet. Disable automatic conversion of text to numbers, dates and formulas where offered. The file protects formula-like values with an apostrophe. Filter for checked rows first. Review partial and failed rows separately.
3. Look at **Additional emails** and **Additional booking**. Compare each candidate with the source pages. If the original listing omitted those fields, a difference may reflect the export settings. A booking link does not establish a subscription. An email address can belong to a different branch or department.
4. If you only have [Compass](https://apify.com/compass/crawler-google-places) data, **Prepare input** turns 1–100 places into a proposed Actor input. The tool strips website query strings and fragments and keeps selected listing fields. Review the saved file, especially websites that identify a location through a query. This step does no scraping. Obtaining fresh enrichment results on Apify can cost credits.

## Import the n8n templates

Use [n8n's import menu](https://docs.n8n.io/workflows/export-import/) to open one workflow JSON file at a time. Use an existing installation. Hosting can have its own costs. Only use data you are authorized to process. A hosted instance may retain inputs and execution history.

**01 · Offline preview** has no external nodes. Execute it manually, open **Create review rows** and check the four results against demo-results.csv. In **Inputs**, replace the fixed text in **results** with your full Aiecco JSON array. Keep the field in fixed text mode. Use the browser tool instead when files must stay on your machine.

**02 · Enrich an existing export** accepts 1–10 public place records in the fixed text field **places**. It skips discovery and uses one Aiecco API call. Include the website and any available listing data. The Actor returns one row per place. A missing website stays visible when at least one other place has a website.

**03 · Compass to Sheets** takes a category, city and result count from 1 to 10. It sends a search to Compass and passes the results to Aiecco. Requests reject oversized batches so you can deliberately split them. If Compass returned no usable websites, inspect its dataset before making another run.

### Only for optional live runs

- Keep **permission** at **OFF** for free testing. Use 01 to preview. The other workflows stop until explicitly armed. n8n may ask you to configure credentials before it can validate those workflows.
- In every HTTP node choose a generic Header Auth credential. Use header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`. Store the token in n8n's credential manager only. Never share credentials, populated workflows or customer input files.
- For optional [Google Sheets](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/sheet-operations/), import sheet-headers.csv into a blank tab called **Leads**. Select a Google credential, the document and tab. Confirm **Append Row** and **Map Automatically**. Enable the last node only if you want to append rows. Rerunning can duplicate them.
- Check [Aiecco pricing](https://apify.com/aiecco/website-technology-detector/pricing) and [Compass pricing](https://apify.com/compass/crawler-google-places/pricing). The templates request per-run ceilings of $0.05 for Aiecco and $0.20 for Compass through the [Apify API](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post). These are separate settings for each request. A live run can consume credits even if a later step fails.
- Set permission to **RUN LIVE** only when ready to spend credits. Execute the full workflow manually once, then return permission to **OFF**. Do not execute individual HTTP nodes with pinned data. The synchronous endpoint can time out after 300 seconds. Check Apify run history before any retry. Reuse an existing Compass export through 02 when possible.

## Reproduce the comparison

Open [benchmark-75.csv](benchmark-75.csv). Sum the Maps and Combined columns for Booking and Email. Each row represents a business. A 1 means evidence appeared in that field, a 0 means no evidence was recorded. Count each business once per column. Skipped and failed rows retain imported data.

The development sample used version 0.5.1 and saved Compass data from Boston, Chicago, Edinburgh and Portland. Of 75 listings, 20 lacked websites and five checks failed. The other 50 include three partial checks. The combined result had booking providers for 36 businesses versus 19 in Compass, and email candidates for 46 versus 36. Some opening hours and ordering fields also used matched reference pages. These results describe coverage in this sample. Actual sites, availability and exports vary.
