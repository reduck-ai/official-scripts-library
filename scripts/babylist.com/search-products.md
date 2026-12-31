# Search Babylist products

Automatically search Babylist products on babylist.com. Search the Babylist Shop by free-text query. Returns the products of the search in the order of the page, up to limit, with total, the number found: id, URL, name, brand, price (the lowest of a range), the price as written, the struck-through list price, the sale badge, a promo code offer (coupon), pictures, rating, review count, badges such as Babylist Exclusive, the line about other variants, category, whether it is FSA and HSA eligible, and whether it is sponsored. Prices are in US dollars. A search with no match returns an empty list.

- Site: babylist.com
- Address: `reduck/babylist.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babylist.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babylist.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `limit` (integer, optional): The most products to return, in the order of the page. Babylist answers a search with all its results at once (total).

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the search found.
- `currency` (string, required)

## FAQ

### What does "Search Babylist products" do?

Search the Babylist Shop by free-text query. Returns the products of the search in the order of the page, up to limit, with total, the number found: id, URL, name, brand, price (the lowest of a range), the price as written, the struck-through list price, the sale badge, a promo code offer (coupon), pictures, rating, review count, badges such as Babylist Exclusive, the line about other variants, category, whether it is FSA and HSA eligible, and whether it is sponsored. Prices are in US dollars. A search with no match returns an empty list.

### How do I automatically search Babylist products on babylist.com?

Ask an AI agent connected to Reduck to run reduck/babylist.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/search-products

### Is there a babylist.com API to search Babylist products?

You do not need one. "Search Babylist products" drives the real babylist.com pages in a browser, so it works whether or not babylist.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns url, items, query, total, currency.

### Do I need to be logged in to babylist.com?

No. It only uses pages of babylist.com that are reachable without signing in.

### Does it change anything on babylist.com, or only read data?

It only reads. It looks things up on babylist.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babylist.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babylist.com/search-products
