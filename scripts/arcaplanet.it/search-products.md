# Search Arcaplanet products

Automatically search Arcaplanet products on arcaplanet.it. Search arcaplanet.it, the Italian pet shop, by free text. Returns one page of results (20 a page): total, page, has_next_page, currency (EUR) and items, each with its id (the variant id get-product takes), url, name, brand, price, list price when the card strikes one, the discount code the page shows with its condition, price per unit, picture, home delivery line, store pickup line, stock flag, Trustpilot rating and review count, and badges. Delivery is to Italy only and the card's delivery line is one promise for the whole country, so ships_to is null. An empty list means the shop found nothing.

- Site: arcaplanet.it
- Address: `reduck/arcaplanet.it/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcaplanet.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/search-products
```

## Input

- `query` (string, required): Free-text search, in Italian, e.g. "crocchette gatto".
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)

## FAQ

### What does "Search Arcaplanet products" do?

Search arcaplanet.it, the Italian pet shop, by free text. Returns one page of results (20 a page): total, page, has_next_page, currency (EUR) and items, each with its id (the variant id get-product takes), url, name, brand, price, list price when the card strikes one, the discount code the page shows with its condition, price per unit, picture, home delivery line, store pickup line, stock flag, Trustpilot rating and review count, and badges. Delivery is to Italy only and the card's delivery line is one promise for the whole country, so ships_to is null. An empty list means the shop found nothing.

### How do I automatically search Arcaplanet products on arcaplanet.it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/search-products

### Is there a arcaplanet.it API to search Arcaplanet products?

You do not need one. "Search Arcaplanet products" drives the real arcaplanet.it pages in a browser, so it works whether or not arcaplanet.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to arcaplanet.it?

No. It only uses pages of arcaplanet.it that are reachable without signing in.

### Does it change anything on arcaplanet.it, or only read data?

It only reads. It looks things up on arcaplanet.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcaplanet.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcaplanet.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcaplanet.it/search-products
