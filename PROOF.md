# Execution proof (local n8n 2.x, official Apify node)

All five were imported through the n8n API and executed against the live Apify Actors with tiny inputs. Status and item counts are read back from the n8n execution record.

## google-maps-new-business-radar
- Execution id: 197 (manual (Test run trigger))
- Status: success
- Final node: Build HTML digest, output items: 1
- Items per node: {"Test run": 1, "Config": 1, "Find new businesses": 5, "Opened recently": 5, "Build HTML digest": 1, "Email digest": 1, "Make CSV": 1}
- Sample (trimmed): `{"subject": "5 new coffee shop businesses in Austin, TX", "count": 5, "topName": "Peach Perfect Coffee & Cafe", "html": "<h2>New coffee shop openings in Austin, TX</h2><p>5 places look newly opened.</p><table border=\"1\" cellpadding=\"6\" cellspacing=\"0\"><tr><th>Business</th><th>Category</th><th>Newness</th><th>Phone</th><..."}`

## website-contact-extractor
- Execution id: 198 (production webhook POST)
- Status: success
- Final node: Reply with contacts, output items: 1
- Items per node: {"Webhook": 1, "Validate input": 1, "Any valid URL?": 1, "Extract contacts": 2, "Merge per domain": 1, "Reply with contacts": 1}
- Sample (trimmed): `{"ok": true, "domains": 2, "withEmail": 1, "results": [{"domain": "buddysplace.com", "company": null, "status": "unreachable", "emails": [], "phones": [], "socials": {}}, {"domain": "shinola.com", "company": "Shinola", "status": "ok", "emails": ["customerservice@shinola.com"], "phones": [{"e164": "+18447446652", "display": "(844) 744-6652"}], "socials": {"linkedin": "https://www.linkedin.com/company/shinola", "facebook": "https://www.facebook.com/shinola", "instagram": "https://www.instagram.com/shinola", "x": "https://x.com/shinola", "youtube": "https://www.youtube.com/c/shinola"}}]}`

## meta-ad-library
- Execution id: 202 (activated schedule run #2 (static data))
- Status: success
- Final node: Build ad summary, output items: 1
- Items per node: {"Every morning": 1, "Fetch competitor ads": 10, "Keep unseen ads": 3, "Newest first": 3, "Limit 25": 3, "Collect ads": 1, "Build ad summary": 1, "Post to chat": 1}
- Sample (trimmed): `{"newAds": 3, "pages": ["Nike", "Depop", "Perfect themes"], "html": "<h2>3 new ads since the last check</h2><div style=\"border:1px solid #ddd;padding:10px;margin:8px 0\"><b>Nike</b> &middot; running 28 days (since 2026-11-18)<br>Get the gear not afraid to put in the wor...", "text": "3 new ads: Nike (https://www.facebook.com/ads/library/?id=3422506447952881)\nDepop (https://www.facebook.com/ads/library/?id=962050096457659)\nPerfect themes (https://www.facebook.com/ads/library/?id=1550534860016399)"}`

## facebook-pages-scraper
- Execution id: 200 (production form submit)
- Status: success
- Final node: Qualified leads CSV, output items: 1
- Items per node: {"Submit page URLs": 1, "Parse URL list": 1, "Scrape Facebook pages": 2, "Score completeness": 2, "Has email or phone?": 2, "Best leads first": 1, "Qualified leads CSV": 1, "Mark as no contact": 1, "Set aside": 1}
- Sample (trimmed): `{"csv_node_binary": ["data"], "sample_scored_row": {"pageName": "nike", "category": "Sportswear Store", "facebookUrl": "https://www.facebook.com/nike/", "email": null, "phone": "+972 54-292-7777", "website": "http://nike.com/", "address": null, "followers": 39480036, "leadScore": 50}}`

## amazon-bestsellers
- Execution id: 204 (activated schedule run #2 (static data))
- Status: success
- Final node: Movers table, output items: 1
- Items per node: {"Every day 6am": 1, "Get Best Sellers": 20, "Compare with last run": 20, "Climbed N+ places": 20, "Movers table": 1}
- Sample (trimmed): `{"movers": 20, "biggest": "blink plus plan with monthly auto-renewal (+5)", "table": "| Rank | Was | Change | Product | Price |\n|---|---|---|---|---|\n| 1 | 6 | +5 | [blink plus plan with monthly auto-renewal](https://www.amazon.com/dp/B08JHCVHTY) | 11.99 |\n| 2 | 7 | +5 | [Apple AirPods Pro 3 Wireless Earbuds with Active Noise Cance](https://www.amazon.com/dp/B0FQFB8FMG) | - |\n| 3 | 8 | +5 | [Apple AirPods 5 Wireless Earbuds with Active Noise Cancellat](https://www.amazon.com/dp/B0HJB69GJL) | - |\n| 4 | 9 | +5 | [Apple AirTag (2nd Generation) - 4 Pack: Tracker for Keychain](https://www.amaz...`

## Notes (honest)
- Schedule workflows were triggered by activating a copy whose schedule was changed to every minute (exported files keep the real weekly/daily schedules); the radar run used the manual trigger.
- Meta ad watcher: run 1 stored all ad ids (10 new); before run 2 three stored ids were removed to simulate unseen ads, run 2 returned exactly those 3 as new.
- Amazon movers: run 1 stored the real baseline ranks; before run 2 every stored rank was shifted by +5 (to simulate a day of movement), run 2 then listed the climbers. The comparison code ran on real Actor data.
- The contact webhook was also called with an empty list and replied 400 as designed (execution 199).
