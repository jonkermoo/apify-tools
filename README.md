apify api's i built


| tool | what it does | good for |
|---|---|---|
| <img src="assets/shopify-scraper.png" width="44" alt=""><br>**[shopify&nbsp;scraper](https://github.com/jonkermoo/shopify-scraper)**<br>[run&nbsp;it&nbsp;on&nbsp;apify](https://apify.com/datacrush/shopify-store-scraper) | paste a public shopify store link and get its products: prices, sale prices, sizes, colors, images and availability, plus stock counts where the store allows it. grab a whole store, one collection, one product, or just what matches a keyword. saves as excel, csv or json. | price tracking, product research, building a catalog |
| <img src="assets/greenhouse-jobs-scraper.png" width="44" alt=""><br>**[greenhouse&nbsp;jobs&nbsp;scraper](https://github.com/jonkermoo/greenhouse-jobs-scraper)**<br>[run&nbsp;it&nbsp;on&nbsp;apify](https://apify.com/datacrush/greenhouse-jobs-scraper) | type a company name and get its open jobs from greenhouse: title, salary, location, department, dates and the full description. filter by title, place, remote or date, or get only the jobs that are new since your last run. saves as excel, csv or json. | job hunting, pay research, seeing who is hiring |

## use it from code

### shopify scraper

node (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('datacrush/shopify-store-scraper').call({
  storeUrls: ['www.allbirds.com'],
  keywords: ['slip on'],
  maxResults: 3,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

or one http request:

```bash
curl -X POST "https://api.apify.com/v2/acts/datacrush~shopify-store-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"storeUrls": ["www.allbirds.com"], "keywords": ["slip on"], "maxResults": 3}'
```

one row of the output, shortened:

```json
{
  "title": "Men's Cruiser Canvas Slip On - Sea Spray (Natural White Sole)",
  "url": "https://www.allbirds.com/products/mens-cruiser-canvas-slip-on-sea-spray-natural-white-sole",
  "vendor": "Allbirds",
  "type": "Shoes",
  "currency": "USD",
  "price": "77.00",
  "compareAtPrice": "110.00",
  "onSale": true,
  "available": true,
  "variantCount": 12,
  "variants": [
    {"title": "8", "sku": "A12851M080", "price": "77.00", "available": true}
  ]
}
```

#### inputs

| field | type | default | what it does |
|---|---|---|---|
| `storeUrls` | array | required | stores, collections or products |
| `keywords` | array | `[]` | keep only matching products |
| `maxResults` | integer | `100` | most rows to save |
| `outputFormat` | string | `"product"` | `"product"` or `"variant"` rows |
| `stockCounts` | boolean | `false` | add units in stock |
| `includeVariants` | boolean | `true` | keep size and color details |
| `enrich` | boolean | `false` | add barcodes, videos and subscription plans (slower) |

### greenhouse jobs scraper

node (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('datacrush/greenhouse-jobs-scraper').call({
  companies: ['Discord', 'Figma'],
  titleKeywords: ['engineer'],
  maxJobs: 20,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

or one http request:

```bash
curl -X POST "https://api.apify.com/v2/acts/datacrush~greenhouse-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies": ["Discord", "Figma"], "titleKeywords": ["engineer"], "maxJobs": 20}'
```

one row of the output, shortened:

```json
{
  "company": "Discord",
  "title": "Account Executive, Media & Entertainment",
  "location": "Los Angeles Metropolitan Area or New York City Metropolitan Area",
  "isRemote": false,
  "departments": ["Advertising Solutions"],
  "salaryMin": 272000,
  "salaryMax": 306000,
  "salaryCurrency": "USD",
  "salaryPeriod": "year",
  "salarySource": "pay range",
  "postedAt": "2026-11-19T21:12:00-05:00",
  "url": "https://job-boards.greenhouse.io/discord/jobs/8945798002"
}
```

#### inputs

| field | type | default | what it does |
|---|---|---|---|
| `companies` | array | required | company names, websites or greenhouse links |
| `titleKeywords` | array | `[]` | keep only matching job titles |
| `excludeKeywords` | array | `[]` | skip titles with these words |
| `locations` | array | `[]` | keep only jobs in these places |
| `remoteOnly` | boolean | `false` | keep only remote jobs |
| `postedWithinDays` | integer | none | keep only recent jobs |
| `maxJobs` | integer | `100` | most jobs to save |
| `maxJobsPerCompany` | integer | `0` | most jobs per company, `0` is no limit |
| `onlyNew` | boolean | `false` | skip jobs you already got |
| `monitorName` | string | none | name for the "only new" memory |
| `includeDescription` | boolean | `true` | add the full job text |

questions or bugs? open an issue here.
