# ScrapeLark agent skills

Agent skills for AI coding assistants (Claude Code, Cursor, Codex and others) that get AliExpress and Temu product
data with ScrapeLark's Apify Actors.

## Install

```bash
npx skills add scrapelark/skills
```

## Skills

| Skill | What it does |
|-------|--------------|
| [apify-aliexpress-product-data](skills/apify-aliexpress-product-data/SKILL.md) | Search AliExpress by keyword (price, exact order count, rating, ship-from, best sellers) and get full product details from links (every variant with its price and stock, every shipping option for a chosen country, specs, photos, seller). |
| [apify-temu-product-data](skills/apify-temu-product-data/SKILL.md) | Search Temu (UK store) by keyword (price, rating, sold count, best sellers), get every variant with its price and stock from product links, and track changes from day to day. |

The skills use the [Apify CLI](https://docs.apify.com/cli) and need an [Apify account](https://apify.com) (the free
plan works).

Disclosure: the skills route to paid Apify Actors built by ScrapeLark:
[AliExpress Search Scraper](https://apify.com/scrapelark/aliexpress-search-scraper) ($2 per 1,000 products),
[AliExpress Product Details Scraper](https://apify.com/scrapelark/aliexpress-product-details) ($3 per 1,000 products)
and [Temu Scraper](https://apify.com/scrapelark/temu-scraper) ($1.50 per 1,000 search results, $7.50 per 1,000 products
with full details). You pay only for products that come back with data.

Examples in code: [AliExpress details in Node.js](https://github.com/scrapelark/how-to-scrape-aliexpress-product-details-in-nodejs),
[AliExpress search in Python](https://github.com/scrapelark/aliexpress-search-scraper-python) and
[Temu in Python](https://github.com/scrapelark/temu-scraper-python).

## License

MIT
