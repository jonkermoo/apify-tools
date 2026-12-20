# data agents

small programs that go get data so i don't have to.

| agent | what it gets | runs on |
|---|---|---|
| <img src="assets/shopify-scraper.png" width="44" alt=""><br>**[shopify&nbsp;scraper](https://github.com/jonkermoo/shopify-scraper)** | products from public shopify stores: prices, sale prices, sizes, colors, images, and stock counts where the store allows it | [apify](https://apify.com/datacrush/shopify-store-scraper) |
| <img src="assets/greenhouse-jobs-scraper.png" width="44" alt=""><br>**[greenhouse&nbsp;jobs&nbsp;scraper](https://github.com/jonkermoo/greenhouse-jobs-scraper)** | open jobs from companies that hire through greenhouse: title, salary, location, dates and the full description | [apify](https://apify.com/datacrush/greenhouse-jobs-scraper) |
| **[job&nbsp;crawler](https://github.com/jonkermoo/tailormade/tree/main/worker/crawler)** | new job postings from greenhouse, lever, adzuna and usajobs, cleaned into one format | azure |

## what comes back

a product, shortened ([code](https://github.com/jonkermoo/shopify-scraper#use-it-from-code)):

```json
{
  "title": "Men's Cruiser Canvas Slip On - Sea Spray (Natural White Sole)",
  "vendor": "Allbirds",
  "currency": "USD",
  "price": "77.00",
  "compareAtPrice": "110.00",
  "onSale": true,
  "available": true,
  "variantCount": 12
}
```

a job, shortened ([code](https://github.com/jonkermoo/greenhouse-jobs-scraper#use-it-from-code)):

```json
{
  "company": "Discord",
  "title": "Account Executive, Media & Entertainment",
  "location": "Los Angeles Metropolitan Area or New York City Metropolitan Area",
  "salaryMin": 272000,
  "salaryMax": 306000,
  "salaryCurrency": "USD",
  "salaryPeriod": "year",
  "postedAt": "2026-11-19T21:12:00-05:00"
}
```

questions or bugs? open an issue here.
