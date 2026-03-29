# How to Scrape We Work Remotely Jobs in Node.js

This example shows how to scrape remote job listings from [We Work Remotely](https://weworkremotely.com) using the [We Work Remotely Scraper](https://apify.com/piotrv1001/we-work-remotely-scraper) Apify actor — no custom scraper code required. Just call the actor via the Apify API client, pass your target URL, and get structured job data back in seconds.

![We Work Remotely scraper results](wwr_results.png)

## What this example does

- Calls the `piotrv1001/we-work-remotely-scraper` Apify actor
- Passes a We Work Remotely category URL as input
- Waits for the actor run to complete
- Fetches the results from the Apify dataset
- Prints each job listing to the console

## Prerequisites

- [Node.js](https://nodejs.org) v18 or higher
- An [Apify account](https://console.apify.com/sign-up)
- An [Apify API token](https://console.apify.com/settings/integrations)

## Installation

```bash
npm install
```

## Environment setup

Copy `.env.example` to `.env` and add your Apify API token:

```bash
cp .env.example .env
```

Then open `.env` and replace the placeholder:

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "searchUrls": [
        "https://weworkremotely.com/categories/remote-front-end-programming-jobs#job-listings"
    ]
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/we-work-remotely-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a full example. Each job listing includes:

- `jobTitle` — the job title
- `companyName` — the hiring company
- `companyLogo` — URL to the company logo image
- `jobLocation` — listed location (e.g. "Worldwide", "US Only")
- `categories` — tags such as "Full-Time", "Anywhere in the World", salary ranges
- `postedTimeAgo` — how long ago the job was posted (e.g. "2d", "4d")
- `jobLink` — direct link to the job posting
- `companyLink` — link to the company's We Work Remotely profile

## Use cases

- **Job board aggregators** — pull remote job listings into your own platform or database
- **Job alert tools** — monitor specific categories for new postings and notify users
- **Salary research** — analyze compensation ranges across remote tech roles
- **Market research** — track hiring trends in remote work by category or location
- **Personal job search automation** — filter and surface relevant roles without manual browsing

## Try the actor on Apify

**[Open the We Work Remotely Scraper on Apify](https://apify.com/piotrv1001/we-work-remotely-scraper)**

## Related resources

- [How to Scrape We Work Remotely Jobs (full tutorial)](https://www.falconscrape.com/blog/how-to-scrape-we-work-remotely-jobs)
- [Apify JavaScript client docs](https://docs.apify.com/api/client/js/docs)

## License

MIT
