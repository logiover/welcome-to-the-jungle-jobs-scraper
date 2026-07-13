# JavaScript (apify-client) — Welcome to the Jungle Jobs Scraper

Call the [Welcome to the Jungle Jobs Scraper](https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper) from Node.js with the official `apify-client` SDK.

## Install

```bash
npm install apify-client
```

## Run and read the dataset

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/welcome-to-the-jungle-jobs-scraper').call({
  query: 'python developer',
  language: 'en',
  contractTypes: ['full_time'],
  maxJobs: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Found ${items.length} jobs`);
for (const job of items) {
  console.log(job.title, '@', job.companyName, '—', job.salaryYearlyMin ?? 'n/a');
}
```

## Remote tech jobs with disclosed salaries

```javascript
const run = await client.actor('logiover/welcome-to-the-jungle-jobs-scraper').call({
  categories: ['tech'],
  remote: ['fulltime'],
  salaryMin: 60000,
  maxJobs: 300,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const withSalary = items.filter((j) => j.hasSalary);
console.log(`${withSalary.length} remote tech jobs with disclosed salary`);
```

## Pull only the fields you need

```javascript
const { items } = await client.dataset(run.defaultDatasetId).listItems({
  fields: ['title', 'companyName', 'salaryYearlyMin', 'salaryYearlyMax', 'remote', 'url'],
});
```

## CommonJS

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_TOKEN' });
// ...same as above
```

See the [README](../README.md) for the full input and output field reference.

▶️ **Run on Apify:** https://apify.com/logiover/welcome-to-the-jungle-jobs-scraper
