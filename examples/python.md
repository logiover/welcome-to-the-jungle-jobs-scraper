# Python (apify-client) — Welcome to the Jungle Jobs Scraper

Call the [Welcome to the Jungle Jobs Scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper) from Python with the official `apify-client` package.

## Install

```bash
pip install apify-client
```

## Run and read the dataset

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/welcome-to-the-jungle-jobs-scraper").call(run_input={
    "query": "python developer",
    "language": "en",
    "contractTypes": ["full_time"],
    "maxJobs": 100,
})

for job in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(job["title"], "@", job.get("companyName"), "-", job.get("salaryYearlyMin"))
```

## Remote tech jobs with disclosed salary into pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/welcome-to-the-jungle-jobs-scraper").call(run_input={
    "categories": ["tech"],
    "remote": ["fulltime"],
    "salaryMin": 60000,
    "maxJobs": 300,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(rows)
df = df[df["hasSalary"] == True]
df.to_csv("wttj_tech_jobs.csv", index=False)
print(df[["title", "companyName", "salaryYearlyMin", "salaryYearlyMax"]].head())
```

## French junior roles with full descriptions

```python
run = client.actor("logiover/welcome-to-the-jungle-jobs-scraper").call(run_input={
    "query": "développeur",
    "language": "fr",
    "contractTypes": ["full_time", "internship"],
    "experienceMax": 2,
    "fetchJobDetails": True,
    "maxJobs": 100,
})

for job in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(job["title"], "-", job.get("description", "")[:120])
```

See the [README](../README.md) for the full input and output field reference.

▶️ **Run on Apify:** https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper
