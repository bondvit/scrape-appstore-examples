# Scrape Appstore — examples

Runnable examples for the **[App Store Reviews Scraper — Apple iTunes RSS | $1/1K](https://apify.com/bovi/appstore-reviews)** on Apify.

Scrape Apple App Store customer reviews: rating, title, body, author, version, date. Uses Apple's open iTunes RSS feed — no API key needed. Pay per review.

## What you get per record
`app_id` · `app_version` · `author` · `author_url` · `body` · `country` · `date` · `parse_confidence` · `rating` · `review_id` · `scraped_at` · `title` · `vote_count` · `vote_sum` · `warnings`

## Quickstart
1. Get your Apify token: <https://console.apify.com/account/integrations>
2. Run a language example below. Both call the actor and print the results.

| Example | File |
|---|---|
| Python (`apify-client`) | [`examples/python/run.py`](examples/python/run.py) |
| JavaScript (`apify-client`) | [`examples/javascript/run.js`](examples/javascript/run.js) |
| Sample output (real records) | [`examples/sample_output.json`](examples/sample_output.json) |

## Example input
```json
{
  "appId": "389801252",
  "country": "us",
  "maxReviews": 200
}
```

## Links
- **Actor on Apify Store:** <https://apify.com/bovi/appstore-reviews>
- **Apify client docs:** [Python](https://docs.apify.com/api/client/python/) · [JavaScript](https://docs.apify.com/api/client/js/)

---
_MIT-licensed examples. The actor runs on the caller's Apify account (you pay platform compute + per-result)._
