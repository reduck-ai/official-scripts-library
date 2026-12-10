# Search CSMobiles products

Automatically search CSMobiles products on csmobiles.com. Searches the products of csmobiles.com (a Spanish electronics shop, prices in EUR) with the shop's search box, with the filters it offers (category, brand, colour, condition, by the labels that `facets` returns) and its sort (relevance or price). Returns the first results of the search (up to `limit`, at most 24) with id, name, link, picture, price, reference, EAN and stock, the number of results, and the filters with their values and counts.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/search-products
```

## Input

- `query` (string, required): The words to search, for example garmin or iphone 17.
- `sort` (string, optional): The order of the results: the shop's relevance, or the price, lowest or highest first.
- `limit` (integer, optional): How many results to return, at most 24 (the first page of the shop).
- `filters` (array, optional): Filters to apply, each one a facet id and a value label as `facets` returns them (for example {"facet": "brand", "value": "Samsung"}, {"facet": "category", "value": "Telefonía"}).

## Output

- `items` (array, required)
- `total` (integer, required): The number of products the search finds.
- `facets` (array, required)

## FAQ

### What does "Search CSMobiles products" do?

Searches the products of csmobiles.com (a Spanish electronics shop, prices in EUR) with the shop's search box, with the filters it offers (category, brand, colour, condition, by the labels that `facets` returns) and its sort (relevance or price). Returns the first results of the search (up to `limit`, at most 24) with id, name, link, picture, price, reference, EAN and stock, the number of results, and the filters with their values and counts.

### How do I automatically search CSMobiles products on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/search-products

### Is there a csmobiles.com API to search CSMobiles products?

You do not need one. "Search CSMobiles products" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, filters.

### What does it return?

It returns items, total, facets.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It only reads. It looks things up on csmobiles.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/search-products
