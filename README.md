# Welcome to the Jungle Jobs Scraper — WTTJ Salary & Companies

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)
[![Run on Apify](https://img.shields.io/badge/▶️_Run_on-Apify-1C7ED6)](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)

> ### ▶️ [**Run the Welcome to the Jungle Jobs Scraper on Apify →**](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)
> Extract WTTJ job listings, salaries and full company data — no API key, no login, thousands of jobs per run.

**Scrape tech and startup job listings from [Welcome to the Jungle](https://www.welcometothejungle.com) (WTTJ)** — one of Europe's fastest-growing job platforms, with thousands of companies hiring across France, the UK, the US and 50+ countries. This **Welcome to the Jungle jobs scraper** turns any keyword or filter into a clean, structured dataset: **job titles, disclosed salary ranges, remote policy, contract type, experience level and full company data** (name, size, funding, website and office locations), plus optional full job descriptions.

Filter by keyword, language (English or French), contract type, remote policy, profession category, experience range and minimum salary — or leave the input empty for a broad pull. **No API key, no login, and no proxy to configure.** Export the results to **JSON, CSV, JSONL, Excel or XML**, or pull them via the Apify API straight into your ATS, job board or analytics pipeline.

---

## ▶️ Run it now

**[https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)** — open the Actor, click **Try for free**, and run it (empty input returns a broad set of jobs) to get thousands of structured WTTJ listings in your dataset.

## ✨ What you get (output fields)

One record per job — **25+ fields** — including:

| Field | Description |
|-------|-------------|
| `jobId` / `slug` / `title` / `url` | Job identifier, slug, title and public listing URL |
| `contractType` | Employment type (`full_time`, `part_time`, `internship`, `freelance`, `apprenticeship`, `temporary`, `vie`, …) |
| `remote` | Remote policy (`fulltime`, `partial`, `punctual`, `no`) |
| `experienceMin` | Minimum years of experience required |
| `salaryYearlyMin` / `salaryYearlyMax` | Disclosed yearly salary range (when published) |
| `salaryCurrency` / `salaryPeriod` / `hasSalary` | Salary currency, period and a disclosure flag |
| `professionName` / `professionCategoryName` / `professionSubCatName` | Role name, category and sub-category |
| `companyName` / `companySlug` / `companyUrl` / `companyLogoUrl` | Company identity |
| `companySize` / `companyFunding` / `companyDescription` / `companyWebsite` | Company data: employees, total raised, pitch and website |
| `offices` | Office locations (city / state / country) |
| `publishedAt` / `language` / `scrapedAt` | Publication date, listing language and scrape timestamp |
| `description` | Full job description (only when **Fetch Full Job Details** is enabled) |

## 💡 Use cases

- **Job boards & aggregators** — build a curated remote-tech or startup job board for Europe.
- **Salary benchmarking** — study salary-transparency trends across startup roles by category and country.
- **Hiring-demand tracking** — monitor demand by technology stack, profession or seniority over time.
- **Recruiting intelligence** — see which companies are actively hiring, how big they are and how much they've raised.
- **ATS / CRM enrichment** — feed WTTJ jobs and company data into your ATS, CRM or job-alert tools.
- **Labor-market research** — assemble structured datasets for compensation and workforce analysis.
- **Company prospecting** — use `companySize`, `companyFunding` and `companyWebsite` to build funded-startup lead lists.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)
Open **[the Actor page](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)**, click **Try for free**, set a `query` (or leave it empty), pick a `language`, add any filters, then press **Start**. Export from the **Output** tab as JSON, CSV, Excel or XML.

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/welcome-to-the-jungle-jobs-scraper \
  --input='{ "query": "python developer", "language": "en", "maxJobs": 100 }'
```

### 3. API / curl (run and get dataset items in one call)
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

### 4. apify-client (JavaScript & Python)
See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md). More curl recipes are in [`examples/api-curl.md`](examples/api-curl.md) and CLI recipes in [`examples/cli.md`](examples/cli.md).

## 📥 Input

Everything is optional — run with defaults for a broad pull, or add filters to narrow.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `query` | string | `""` | Free-text keyword (matched against title and description). Empty = all jobs. |
| `language` | string (dropdown) | `en` | `en` (English listings) or `fr` (French listings). |
| `contractTypes` | array (multi-select) | `[]` | e.g. `full_time`, `part_time`, `internship`, `freelance`, `apprenticeship`, `temporary`, `graduate_program`, `vie`. Empty = all. |
| `remote` | array (multi-select) | `[]` | `fulltime`, `partial`, `punctual`, `no`. Empty = all. |
| `categories` | array | `[]` | Profession categories matched by keyword (e.g. `tech`, `sales`, `finance`, `marketing`, `hr`, `product`). Empty = all. |
| `experienceMin` / `experienceMax` | integer | — | Experience-years range filter. |
| `salaryMin` | integer | — | Minimum disclosed yearly salary (applies only to jobs with published salary). |
| `maxJobs` | integer | `100` | Maximum jobs saved. `0` = unlimited. |
| `fetchJobDetails` | boolean | `false` | Also fetch the full job description per job (richer output, slower). |

> **Categories** are matched against the live category list — e.g. `tech` → Tech & Engineering, `sales` → Sales & Customer Service, `finance` → Business & Finance, `marketing` → Communication/Marketing, `hr` → HR & People, `product` → Project & Product Management. Enabling `fetchJobDetails` adds the full description to each row.

## 📤 Output

Results are stored in an Apify dataset — one row per job — exportable to JSON, CSV, JSONL, Excel or XML. A realistic sample item:

```json
{
  "jobId": "abc123xyz",
  "slug": "senior-backend-engineer",
  "title": "Senior Backend Engineer",
  "url": "https://www.welcometothejungle.com/en/companies/stripe/jobs/senior-backend-engineer",
  "contractType": "full_time",
  "remote": "partial",
  "experienceMin": 3,
  "salaryYearlyMin": 65000,
  "salaryYearlyMax": 90000,
  "salaryCurrency": "EUR",
  "salaryPeriod": "yearly",
  "hasSalary": true,
  "professionName": "Backend Developer",
  "professionCategoryName": "Tech & Engineering",
  "companyName": "Stripe",
  "companySlug": "stripe",
  "companyUrl": "https://www.welcometothejungle.com/en/companies/stripe",
  "companyLogoUrl": "https://.../logo.png",
  "companySize": 7000,
  "companyFunding": 15000000,
  "companyWebsite": "https://stripe.com",
  "offices": [{ "city": "Paris", "country": "France", "countryCode": "FR" }],
  "publishedAt": "2026-07-01T09:00:00Z",
  "language": "en",
  "scrapedAt": "2026-07-06T11:00:00.000Z"
}
```

## 🔗 Integrations & automation

- **Schedules** — refresh your job feed daily or weekly on Apify.
- **Webhooks** — fire a notification or downstream job the moment a run finishes (e.g. alert on new matching roles).
- **Google Sheets / Amazon S3 / warehouses** — push results to a spreadsheet, S3, BigQuery, Snowflake or Postgres.
- **Zapier, Make, n8n, Pipedream** — connect through the Apify integration to build no-code hiring and alerting workflows.
- **ATS / Slack** — feed structured jobs into your ATS or post new matches to a Slack channel.

## 📦 Export formats

CSV · JSON · JSONL · Excel (XLSX) · XML — download from the **Output** tab or via the API (see [`examples/api-curl.md`](examples/api-curl.md)).

## ❓ FAQ

### How do I scrape Welcome to the Jungle jobs without an API key?
Open the [Actor](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper), set a keyword (or leave it empty) and run it — no login, no proxy and no API key. Only a free Apify account is required.

### Is this a Welcome to the Jungle API alternative?
Effectively yes. WTTJ has no public jobs API, so this Actor acts as an unofficial API alternative that returns structured job, salary and company data you can export or pull via REST.

### How do I get remote tech jobs with salaries from WTTJ?
Set `categories` to `tech`, `remote` to `fulltime`, and `salaryMin` above zero — the Actor returns fully remote tech roles that have disclosed salary ranges, along with company data and offices.

### Can I scrape French-language jobs on Welcome to the Jungle?
Yes. Set `language` to `fr` to return French-language listings, which mostly come from companies hiring in France. Use `en` for English listings from international companies.

### Will the salary always be present?
Salary appears only when a company chooses to disclose it. Use the `hasSalary` flag to filter to jobs with published pay, and `salaryMin` to set a floor.

### How do I export Welcome to the Jungle jobs to CSV or Excel?
Run the Actor, open the **Output** tab, and choose CSV, JSON, JSONL, Excel or XML — or pull the dataset via the Apify API. See [`examples/api-curl.md`](examples/api-curl.md).

### How many jobs can I scrape in one run?
Thousands. Set `maxJobs` to `0` for unlimited, or a number for a capped run. The Actor paginates automatically.

### What does "Fetch Full Job Details" do?
Enabling `fetchJobDetails` adds the full job description to each row. It produces richer output but runs slower because it retrieves extra detail per job.

### How fresh is the data?
Listings reflect what's currently posted, so running on a schedule keeps your feed up to date as companies add and remove jobs.

### Is it free to try?
You can run it on the Apify free tier before scaling up. Pricing is pay-per-result — see the **Pricing** tab on the [Actor page](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper).

## 🔎 Related actors

- **[Indeed Jobs Scraper](https://apify.com/logiover/indeed-jobs-scraper)** — jobs, salaries and companies from Indeed.
- **[Greenhouse Job Board Scraper](https://apify.com/logiover/greenhouse-job-board-scraper)** — ATS job boards by company.

Browse the full jobs suite at **[apify.com/logiover](https://apify.com/logiover)** — 180+ actors across jobs, real estate, crypto, social media and B2B data.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform.
▶️ **Run it:** [https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper)

Released under the [MIT License](LICENSE) · © 2026 logiover
