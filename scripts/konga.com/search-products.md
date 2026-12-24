# Search Konga products

Automatically search Konga products on konga.com. Search konga.com (Nigeria) by free-text query. Returns the first page of results (up to 40, sponsored products left out) with the total count Konga gives: each product's SKU, name, URL, price and price before a discount in naira, discount badge, seller, brand, picture, rating and review count, stock flag and the delivery options Konga marks (free shipping, pay on delivery, express, pickup). An empty list means Konga found no product for the query.

- Site: konga.com
- Address: `reduck/konga.com/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/konga.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/konga.com/search-products
```

## Input

- `query` (string, required): Free-text search query.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Konga products" do?

Search konga.com (Nigeria) by free-text query. Returns the first page of results (up to 40, sponsored products left out) with the total count Konga gives: each product's SKU, name, URL, price and price before a discount in naira, discount badge, seller, brand, picture, rating and review count, stock flag and the delivery options Konga marks (free shipping, pay on delivery, express, pickup). An empty list means Konga found no product for the query.

### How do I automatically search Konga products on konga.com?

Ask an AI agent connected to Reduck to run reduck/konga.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/search-products

### Is there a konga.com API to search Konga products?

You do not need one. "Search Konga products" drives the real konga.com pages in a browser, so it works whether or not konga.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to konga.com?

No. It only uses pages of konga.com that are reachable without signing in.

### Does it change anything on konga.com, or only read data?

It only reads. It looks things up on konga.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/konga.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/konga.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/konga.com/search-products
