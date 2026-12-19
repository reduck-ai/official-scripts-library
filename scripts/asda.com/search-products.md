# Search ASDA Groceries products

Automatically search ASDA Groceries products on asda.com. Search ASDA Groceries (asda.com/groceries) by free text, one page of up to 60 results at a time: each product's id, URL, name, brand, price in pounds, price before a Rollback, price per unit, ASDA's price type (List, Rollback, Dropped...), offer badge (for example "Any 2 for £4"), label (for example "New"), size, picture, rating, review count, whether it is in stock and whether it is sponsored. Returns the total count of results and the count of pages. An empty items list means ASDA found nothing for the query. Prices are those of ASDA's default store, for a shopper who has not set a postcode. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: asda.com
- Address: `reduck/asda.com/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asda.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asda.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, from 1. total_pages says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `total_results` (integer, required)

## FAQ

### What does "Search ASDA Groceries products" do?

Search ASDA Groceries (asda.com/groceries) by free text, one page of up to 60 results at a time: each product's id, URL, name, brand, price in pounds, price before a Rollback, price per unit, ASDA's price type (List, Rollback, Dropped...), offer badge (for example "Any 2 for £4"), label (for example "New"), size, picture, rating, review count, whether it is in stock and whether it is sponsored. Returns the total count of results and the count of pages. An empty items list means ASDA found nothing for the query. Prices are those of ASDA's default store, for a shopper who has not set a postcode. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search ASDA Groceries products on asda.com?

Ask an AI agent connected to Reduck to run reduck/asda.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/search-products

### Is there a asda.com API to search ASDA Groceries products?

You do not need one. "Search ASDA Groceries products" drives the real asda.com pages in a browser, so it works whether or not asda.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, total_pages, total_results.

### Do I need to be logged in to asda.com?

No. It only uses pages of asda.com that are reachable without signing in.

### Does it change anything on asda.com, or only read data?

It only reads. It looks things up on asda.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asda.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asda.com/search-products
