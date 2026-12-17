# Apify + n8n workflows

Five working n8n workflows built on the official **Apify** node (`@apify/n8n-nodes-apify`). Each one solves a different job, with a different trigger and a different shape. Each was imported into a local n8n instance and executed end to end against the live Apify Actor before publishing (see [PROOF.md](PROOF.md)).

**About cost:** the Actors are pay-per-event on Apify, so every run is billed by Apify according to the Actor's pricing page. The defaults here keep results small (5 to 25 items per run) so a test run costs very little. Raise the limits only when you need to. Apify's free plan includes monthly platform credit that you can use to try these.

**Common setup for every workflow**
1. Create an Apify account and open the Actor linked in the workflow's section.
2. In Apify Console go to Settings > API & Integrations and copy your API token.
3. In n8n, create an **Apify API** credential with that token and select it on the Apify node.
4. Import the JSON (n8n: top-right menu > *Import from File*, or paste the raw URL via *Import from URL*), read the sticky note, edit the inputs, click *Test workflow*, then activate.

Requires n8n with the Apify community node installed (Settings > Community nodes > `@apify/n8n-nodes-apify`; it is verified, so it also appears in the nodes panel on n8n Cloud).

| # | Workflow | Trigger | File |
|---|---|---|---|
| 1 | Weekly new-business radar | Schedule (weekly) | [workflows/google-maps-new-business-radar.json](workflows/google-maps-new-business-radar.json) |
| 2 | Contact finder API | Webhook | [workflows/website-contact-extractor.json](workflows/website-contact-extractor.json) |
| 3 | Daily competitor ad watcher | Schedule (daily) | [workflows/meta-ad-library.json](workflows/meta-ad-library.json) |
| 4 | Facebook page lead qualifier | n8n Form | [workflows/facebook-pages-scraper.json](workflows/facebook-pages-scraper.json) |
| 5 | Amazon Best Sellers rank movers | Schedule (daily) | [workflows/amazon-bestsellers.json](workflows/amazon-bestsellers.json) |

---

## 1. Weekly new-business radar

**Problem:** agencies, suppliers and local-service sellers want to reach new businesses in the first weeks after they open, before competitors do. Finding them by hand on a map is slow.

**What it does:** every Monday it asks the Actor for freshly opened places in one city and category, filters them by a "newness" score, then produces an HTML digest email and a CSV file in parallel.

**Nodes:** Schedule Trigger + manual Test run > Edit Fields (city, category, min score, max results) > Apify (Run Actor and get dataset) > Filter > (Code builds HTML digest > Send Email, shipped disabled) and (Convert to File CSV).

**Setup:** the common four steps above, then edit the **Config** node. Enable the **Email digest** node after choosing your SMTP credential.

**Actor:** [Newly Opened & Opening Soon Businesses: Google Maps Radar](https://apify.com/transparent_meteorite/google-maps-new-business-radar?fpr=rnmakg)

**Import:** `workflows/google-maps-new-business-radar.json`

---

## 2. Contact finder API

**Problem:** you have a list of company websites and need clean emails and phone numbers, ideally from another tool or a form, without opening a spreadsheet.

**What it does:** exposes a webhook. POST `{"urls":["https://example.com"]}` and get one JSON record per domain with de-duplicated emails, normalized phone numbers and social links. Bad input gets a 400 reply.

**Nodes:** Webhook > Code (validate and normalize URLs) > IF > Apify (Run Actor and get dataset) > Code (merge per domain) > Respond to Webhook (plus a second Respond to Webhook for the 400 branch).

**Setup:** the common four steps above. Activate the workflow, then call the webhook's production URL:

```
curl -X POST <your-webhook-url> -H "Content-Type: application/json" -d '{"urls":["https://example.com"]}'
```

**Actor:** [Website Email Extractor & Contact Details Scraper](https://apify.com/transparent_meteorite/website-contact-extractor?fpr=rnmakg)

**Import:** `workflows/website-contact-extractor.json`

---

## 3. Daily competitor ad watcher

**Problem:** checking a competitor's Meta Ad Library page every day is tedious, and you only care about ads that are new since yesterday.

**What it does:** every morning it fetches the active ads for a competitor name or keyword and keeps only ads whose ID it has not seen before. It remembers seen IDs in the workflow's static data, sorts the new ads newest first, caps the list, and builds an HTML and plain-text summary for a chat message.

**Nodes:** Schedule Trigger + manual Test run > Apify (Run Actor and get dataset) > Code (static-data diff) > Sort > Limit > Aggregate > Code (summary) > HTTP Request (Slack or Discord webhook, shipped disabled).

**Setup:** the common four steps above. Put your competitor or keyword in the Apify node input, paste your chat webhook URL on the disabled node, enable it and activate. Static data is stored only for activated runs.

**Actor:** [Meta Ad Library Scraper with Variations](https://apify.com/transparent_meteorite/meta-ad-library?fpr=rnmakg)

**Import:** `workflows/meta-ad-library.json`

---

## 4. Facebook page lead qualifier

**Problem:** you have a pile of Facebook business pages and need to know which ones are actually reachable by email or phone.

**What it does:** shows a small web form. Paste page URLs, one per line. It scrapes each page, scores how complete the contact data is, splits pages into "has email or phone" and "no contact", and writes a CSV of the qualified leads sorted by score.

**Nodes:** n8n Form Trigger > Code (parse URLs) > Apify (Run Actor and get dataset) > Code (score) > IF > Sort > Convert to File (CSV) on the true branch, and Edit Fields > No Operation on the false branch.

**Setup:** the common four steps above. Activate, open the form's production URL, submit your page URLs, and download the CSV from the execution.

**Actor:** [Facebook Pages Scraper: Contacts, Followers, Ads](https://apify.com/transparent_meteorite/facebook-pages-scraper?fpr=rnmakg)

**Import:** `workflows/facebook-pages-scraper.json`

---

## 5. Amazon Best Sellers rank movers

**Problem:** sellers and affiliate sites want to spot products that are climbing a Best Sellers list before everyone else notices.

**What it does:** every day it reads one category, compares each product's rank to the previous run (kept in static data), keeps products that climbed at least N places, and prints a Markdown table of the movers. The first activated run stores a baseline; movers appear from the second run onward.

**Nodes:** Schedule Trigger + manual Test run > Apify (Run Actor and get dataset) > Code (compare with last run) > Filter > Code (movers table).

**Setup:** the common four steps above. Set the category slug and country in the Apify node input and N in the Filter node. Static data is stored only for activated runs.

**Actor:** [Amazon Best Sellers Scraper: Ranks, Prices, 21 Countries](https://apify.com/transparent_meteorite/amazon-bestsellers?fpr=rnmakg)

**Import:** `workflows/amazon-bestsellers.json`

---

## Notes

- No secrets are included. Workflows reference an Apify credential by name only; you create your own.
- Links to Apify may contain a referral code. Using it costs you nothing.
- MIT licensed, see [LICENSE](LICENSE).
