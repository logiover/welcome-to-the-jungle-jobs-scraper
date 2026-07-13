# Apify CLI — Welcome to the Jungle Jobs Scraper

Run the [Welcome to the Jungle Jobs Scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper) from your terminal. These snippets **call the hosted Actor**.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Search by keyword (English)

```bash
apify call logiover/welcome-to-the-jungle-jobs-scraper \
  --input='{
    "query": "python developer",
    "language": "en",
    "maxJobs": 100
  }'
```

## Remote full-time tech jobs

```bash
apify call logiover/welcome-to-the-jungle-jobs-scraper \
  --input='{
    "query": "",
    "language": "en",
    "contractTypes": ["full_time"],
    "remote": ["fulltime"],
    "categories": ["tech"],
    "maxJobs": 200
  }'
```

## Backend roles with a disclosed salary floor

```bash
apify call logiover/welcome-to-the-jungle-jobs-scraper \
  --input='{
    "query": "python backend",
    "language": "en",
    "contractTypes": ["full_time"],
    "salaryMin": 50000,
    "maxJobs": 100
  }'
```

## Junior roles in French, with full descriptions

```bash
apify call logiover/welcome-to-the-jungle-jobs-scraper \
  --input='{
    "query": "développeur",
    "language": "fr",
    "contractTypes": ["full_time", "internship"],
    "experienceMax": 2,
    "fetchJobDetails": true,
    "maxJobs": 100
  }'
```

## Save the input to a file and reuse it

```bash
cat > input.json <<'JSON'
{
  "query": "data scientist",
  "language": "en",
  "categories": ["tech"],
  "maxJobs": 0
}
JSON

apify call logiover/welcome-to-the-jungle-jobs-scraper --input="$(cat input.json)"
```

## Notes

- Leave `query` empty for a broad pull; add `contractTypes`, `remote`, `categories`, `experienceMin/Max` or `salaryMin` to narrow.
- Set `maxJobs` to `0` for unlimited results.
- Full field reference and input table: see the [README](../README.md).

▶️ **Run on Apify:** https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper
