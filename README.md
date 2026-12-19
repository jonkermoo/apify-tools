# apify tools

small tools that turn websites into spreadsheets. they run on [apify](https://apify.com), so there's nothing to install.

| tool | what it does | good for |
|---|---|---|
| <img src="assets/shopify-scraper.png" width="44" alt=""><br>**[shopify&nbsp;scraper](https://github.com/jonkermoo/shopify-scraper)**<br>[run&nbsp;it&nbsp;on&nbsp;apify](https://apify.com/datacrush/shopify-store-scraper) | paste a public shopify store link and get its products: prices, sale prices, sizes, colors, images and availability, plus stock counts where the store allows it. grab a whole store, one collection, one product, or just what matches a keyword. saves as excel, csv or json. | price tracking, product research, building a catalog |

## use it from code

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

### inputs

| field | type | default | what it does |
|---|---|---|---|
| `storeUrls` | array | required | stores, collections or products |
| `keywords` | array | `[]` | keep only matching products |
| `maxResults` | integer | `100` | most rows to save |
| `outputFormat` | string | `"product"` | `"product"` or `"variant"` rows |
| `stockCounts` | boolean | `false` | add units in stock |
| `includeVariants` | boolean | `true` | keep size and color details |
| `enrich` | boolean | `false` | add barcodes, videos and subscription plans (slower) |

questions or bugs? open an issue here.
