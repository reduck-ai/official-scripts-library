# Search CSMobiles products

Automatically search CSMobiles products on csmobiles.com. Searches the products of csmobiles.com (a Spanish electronics shop, prices in EUR), in its store for Spain, Portugal, France, Germany or Italy (`country`), with the filters it offers (category, brand, colour, condition, in stock and more, by the labels that `facets` returns), a price range and its sort (relevance or price). Returns the first results of the search (up to `limit`, at most 24) with id, name, link, pictures, price, price before a discount, reference, EAN and stock, the number of results, and the filters with their values and counts. The results show no condition, shipping or delivery: get-product gives them.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/search-products
```

## Input

- `query` (string, required): The words to search, for example garmin or iphone 17.
- `sort` (string, optional): The order of the results: the shop's relevance, or the price, lowest or highest first. The shop sorts on a price that can be some days old, so a few results can be out of order.
- `limit` (integer, optional): How many results to return, at most 24 (the first page of the shop).
- `country` (string, optional): The country to deliver to, among those of the shop's store menu: the search runs in that country's store, in its language, and the links lead to the pages that give its shipping price. Without it, Spain.
- `filters` (array, optional): Filters to apply, each one a facet id and a value label as `facets` returns them (for example {"facet": "brand", "value": "Samsung"}, {"facet": "category", "value": "Telefonía"}).
- `max_price` (number, optional): The highest price of the results, in EUR. The shop filters on a price that can be some days old.
- `min_price` (number, optional): The lowest price of the results, in EUR. The shop filters on a price that can be some days old.

## Output

- `items` (array, required)
- `total` (integer, required): The number of products the search finds.
- `facets` (array, required)

## FAQ

### What does "Search CSMobiles products" do?

Searches the products of csmobiles.com (a Spanish electronics shop, prices in EUR), in its store for Spain, Portugal, France, Germany or Italy (`country`), with the filters it offers (category, brand, colour, condition, in stock and more, by the labels that `facets` returns), a price range and its sort (relevance or price). Returns the first results of the search (up to `limit`, at most 24) with id, name, link, pictures, price, price before a discount, reference, EAN and stock, the number of results, and the filters with their values and counts. The results show no condition, shipping or delivery: get-product gives them.

### How do I automatically search CSMobiles products on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/search-products

### Is there a csmobiles.com API to search CSMobiles products?

You do not need one. "Search CSMobiles products" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, country, filters, max_price, min_price.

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
