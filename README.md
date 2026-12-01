# ScrapeLark agent skills

Agent skills for AI coding assistants (Claude Code, Cursor, Codex and others) that get AliExpress product data with
ScrapeLark's Apify Actors.

## Install

```bash
npx skills add scrapelark/skills
```

## Skills

| Skill | What it does |
|-------|--------------|
| [apify-aliexpress-product-data](skills/apify-aliexpress-product-data/SKILL.md) | Search AliExpress by keyword (price, exact order count, rating, ship-from, best sellers) and get full product details from links (every variant with its price and stock, every shipping option for a chosen country, specs, photos, seller). |

The skill uses the [Apify CLI](https://docs.apify.com/cli) and needs an [Apify account](https://apify.com) (the free
plan works).

Disclosure: the skills route to paid Apify Actors built by ScrapeLark:
[AliExpress Search Scraper](https://apify.com/scrapelark/aliexpress-search-scraper) ($2 per 1,000 products) and
[AliExpress Product Details Scraper](https://apify.com/scrapelark/aliexpress-product-details) ($7 per 1,000 products).
You pay only for products that come back with data.

Node.js example: [how-to-scrape-aliexpress-product-details-in-nodejs](https://github.com/scrapelark/how-to-scrape-aliexpress-product-details-in-nodejs)

## License

MIT
