# Google News Scraper (RSS, any country)

This Google News scraper searches Google News by keyword, publication or topic for the country and language you choose and returns structured articles: headline, publisher, publish time, snippet, related coverage, the Google link and, when it can decode it, the real publisher URL. It reads the public Google News RSS feeds over plain HTTP, so it needs no browser, no Google account and no API key.

It is built for media monitoring, PR and competitor tracking, news datasets for research and AI pipelines, and anyone who wants Google News results in a table instead of a feed reader. One row is one article with 15 fields, including `publishedAt` in UTC and `scrapedAt` for your own de-duplication between runs.

**Where it runs:** [https://apify.com/graphphd/google-news-scraper](https://apify.com/graphphd/google-news-scraper) on the Apify platform. **Price:** $1.50 per 1,000 articles, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/google-news-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/google-news-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "queries": [
    "electric vehicles"
  ],
  "language": "en",
  "country": "US",
  "timeWindow": "7d",
  "maxArticlesPerQuery": 100,
  "maxResults": 100,
  "resolveUrls": true
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `queries` | list | prefilled: `["electric vehicles", "\"Apify\""]` | Keywords or phrases. Google operators work: "exact phrase", -exclude, OR, intitle:, allintext:. |
| `sites` | list |  | Latest articles from specific domains, e.g. reuters.com. |
| `topics` | list |  | WORLD, NATION, BUSINESS, TECHNOLOGY, ENTERTAINMENT, SPORTS, SCIENCE, HEALTH. |
| `topStories` | boolean | `false` | Also fetch the front-page feed for the chosen country and language. |
| `feedUrls` | list |  | Any news.google.com/rss URL, e.g. a publication or custom topic feed. |
| `language` | string | `"en"` | Two-letter code (en, de, uk, ru, es...) or full locale (en-GB). |
| `country` | string | `"US"` | Two-letter country code (US, GB, DE, UA, PL...). |
| `timeWindow` | choice | `""` | Only articles from the last period: 1h, 12h, 1d, 7d, 30d, 1y. |
| `dateFrom` | string |  | Only articles published on or after this date (search queries and publications). |
| `dateTo` | string |  | Only articles published on or before this date. Empty = today. |
| `excludeSources` | list |  | Drop articles whose source name or domain contains one of these, e.g. Yahoo, msn.com, press release. |
| `maxArticlesPerQuery` | integer | `100` | Google serves 100 per feed. Above 100 the Actor splits the period (dateFrom/dateTo, or timeWindow of a week or more) into date windows and reads one feed per window, so 7d can give up to 700 articles per query. |
| `maxResults` | integer | `1000` | Stop after this many articles. You pay per article saved. |
| `resolveUrls` | boolean | `true` | Decode Google's redirect links into the real article URLs (one extra request per article). |
| `onlyNew` | boolean | `false` | Remember the articles you already received and save only the ones not seen before. |
| `stateName` | string |  | Optional. Separate onlyNew memories for different schedules or query sets, e.g. competitors. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Only new rows on every run

Switch on `onlyNew` and give the watch a `stateName`. The Actor remembers what it already delivered under that name and the next run saves only rows it has not seen before, so a daily schedule produces a clean stream of new articles without duplicates. Skipped rows are not charged. The second example input does exactly that:

```json
{
  "queries": [
    "electric vehicles"
  ],
  "language": "en",
  "country": "US",
  "timeWindow": "7d",
  "maxArticlesPerQuery": 100,
  "maxResults": 100,
  "resolveUrls": true,
  "onlyNew": true,
  "stateName": "ev-news"
}
```

To start over, run with a new `stateName`.

## Output

One row per article. Fields in the sample: `country`, `description`, `feedType`, `googleLink`, `guid`, `language`, `link`, `publishedAt`, `query`, `relatedArticles`, `scrapedAt`, `source`, `sourceUrl`, `title`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the public Google News RSS feeds. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
