# REST API / curl — Welcome to the Jungle Jobs Scraper

Call the [Welcome to the Jungle Jobs Scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper) over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token.

## Run and get dataset items in one request

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~welcome-to-the-jungle-jobs-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "product manager",
    "language": "en",
    "contractTypes": ["full_time"],
    "maxJobs": 100
  }'
```

## Get remote tech jobs with salaries as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~welcome-to-the-jungle-jobs-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["tech"],
    "remote": ["fulltime"],
    "salaryMin": 60000,
    "maxJobs": 500
  }' \
  -o wttj_jobs.csv
```

## Start an async run

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~welcome-to-the-jungle-jobs-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "data engineer", "language": "en", "maxJobs": 0 }'
```

The response contains a run `id` and a `defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"
```

## Download the dataset

```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&clean=true&format=json" -o jobs.json

# Excel
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=xlsx" -o jobs.xlsx
```

## Only pull selected fields

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&fields=title,companyName,salaryYearlyMin,salaryYearlyMax,url&format=csv"
```

## Tips

- `run-sync-get-dataset-items` is ideal for capped runs (`maxJobs` set); for large pulls, start an async run and download the dataset afterward.
- Add `&format=csv|json|jsonl|xlsx|xml` to any dataset request to change the export format.
- See the [README](../README.md) for the full input and output field reference.

▶️ **Run on Apify:** https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper
