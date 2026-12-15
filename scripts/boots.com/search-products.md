# Search Boots products

Automatically search Boots products on boots.com. Search Boots (boots.com, UK) by free-text query, with Boots' own filters (brand, category, rating, promotions and the product attributes its left column offers, as group:value) and sort order. Returns the first page of results as Boots loads it (about 46 to 48 products), the total count Boots states, the filters available for this search with their counts, and for each product its URL, name, brand, price in GBP, the struck-through price and its label ("Was" or "Worth"), the saving, the unit price, rating and review count, picture, the promotion texts of the card and whether it is in stock. A search with no match returns an empty list. Boots refuses many browsers outside the UK: run it on a cloud browser in the UK (browser: "cloud", country: "GB").

- Site: boots.com
- Address: `reduck/boots.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Boots' search box.
- `sort` (string, optional): Boots' sort order: mostRelevant (the default), priceLowToHigh, priceHighToLow, topRated, bestSeller, newest.
- `limit` (integer, optional): Return at most this many products of the page.
- `filters` (array, optional): Filters of Boots' left column, each as group:value, from the filters this script returns for the same query (for example "brand:Boots" or "roundedReviewScore:4"). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products Boots states for this search.
- `filters` (array, required): The filters Boots offers for this search. Pass group:value back in filters.
- `currency` (string, required): ISO 4217 code of every price: GBP.

## FAQ

### What does "Search Boots products" do?

Search Boots (boots.com, UK) by free-text query, with Boots' own filters (brand, category, rating, promotions and the product attributes its left column offers, as group:value) and sort order. Returns the first page of results as Boots loads it (about 46 to 48 products), the total count Boots states, the filters available for this search with their counts, and for each product its URL, name, brand, price in GBP, the struck-through price and its label ("Was" or "Worth"), the saving, the unit price, rating and review count, picture, the promotion texts of the card and whether it is in stock. A search with no match returns an empty list. Boots refuses many browsers outside the UK: run it on a cloud browser in the UK (browser: "cloud", country: "GB").

### How do I automatically search Boots products on boots.com?

Ask an AI agent connected to Reduck to run reduck/boots.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products

### Is there a boots.com API to search Boots products?

You do not need one. "Search Boots products" drives the real boots.com pages in a browser, so it works whether or not boots.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, filters.

### What does it return?

It returns url, items, query, total, filters, currency.

### Do I need to be logged in to boots.com?

No. It only uses pages of boots.com that are reachable without signing in.

### Does it change anything on boots.com, or only read data?

It only reads. It looks things up on boots.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.com/search-products
