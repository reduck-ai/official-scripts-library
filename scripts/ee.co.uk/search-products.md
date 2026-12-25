# Search EE products

Automatically search EE products on ee.co.uk. Search the EE shop (ee.co.uk) by free text, one page of 12 products at a time, in the shop's featured order: phones, tablets, laptops, accessories and good as new devices. Each product gives its name as the card writes it, the price the card shows first with its own words (for phones usually the monthly price of a plan, "From £44.70 a month"), the card's other price lines (first month, later price rises, a one-off price), the was price when the card shows one, the badge above the card ("Trade in and get up to £480"), its colours, picture, brand, rating and review count, and the link and id of its product page, which Get EE product takes. A product sold only with a plan has no such page: its url is null. total_results and total_pages say how many there are; a page past the last returns an empty list. EE delivers in the United Kingdom only and its cards name no delivery place or price.

- Site: ee.co.uk
- Address: `reduck/ee.co.uk/search-products`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ee.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search, for example "iphone 17" or "samsung tablet".
- `page` (integer, optional): Page of results, 12 a page; total_pages says when to stop.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `total_results` (integer, required)
- `url` (string, optional)

## FAQ

### What does "Search EE products" do?

Search the EE shop (ee.co.uk) by free text, one page of 12 products at a time, in the shop's featured order: phones, tablets, laptops, accessories and good as new devices. Each product gives its name as the card writes it, the price the card shows first with its own words (for phones usually the monthly price of a plan, "From £44.70 a month"), the card's other price lines (first month, later price rises, a one-off price), the was price when the card shows one, the badge above the card ("Trade in and get up to £480"), its colours, picture, brand, rating and review count, and the link and id of its product page, which Get EE product takes. A product sold only with a plan has no such page: its url is null. total_results and total_pages say how many there are; a page past the last returns an empty list. EE delivers in the United Kingdom only and its cards name no delivery place or price.

### How do I automatically search EE products on ee.co.uk?

Ask an AI agent connected to Reduck to run reduck/ee.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/search-products

### Is there a ee.co.uk API to search EE products?

You do not need one. "Search EE products" drives the real ee.co.uk pages in a browser, so it works whether or not ee.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, total_pages, total_results.

### Do I need to be logged in to ee.co.uk?

No. It only uses pages of ee.co.uk that are reachable without signing in.

### Does it change anything on ee.co.uk, or only read data?

It only reads. It looks things up on ee.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ee.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ee.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ee.co.uk/search-products
