# Search Boots Ireland products

Automatically search Boots Ireland products on boots.ie. Search Boots Ireland (boots.ie) by free-text query, with the site's own filters (brand, category, rating, promotions and the product attributes of its left column, as group:value), a price range, a switch that hides out of stock items, and the sort order. Returns one page of up to 48 products with the total count, the filters offered for this search with their counts, and for each product its URL, name, brand, price in euro, the price before a discount and the saving, the unit price, the code to type or the Advantage Card offer to pay less, rating and review count, picture, promotion texts and stock. Boots sends some terms to a page of its own: a listing page (for example "sale") then gives its products; for a brand or campaign page (for example "no7"), Boots' search results for the term are returned; redirected_to gives the page in both cases. A term that Boots answers only with such a page (for example "chanel") is refused with an error that gives the page. A search with no match returns an empty list. Prices and delivery are for Ireland.

- Site: boots.ie
- Address: `reduck/boots.ie/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.ie/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.ie/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Boots' search box.
- `page` (integer, optional): Page of results, 48 products each. has_next_page says when to stop.
- `sort` (string, optional): Boots' sort order: mostRelevant (the default), priceLowToHigh, priceHighToLow, topRated, bestSeller, newest.
- `limit` (integer, optional): Return at most this many products of the page.
- `filters` (array, optional): Filters of the left column, each as group:value, from the filters this script returns for the same query (for example "brand:Boots" or "roundedReviewScore:4"). Values of one group are alternatives; different groups all apply.
- `price_max` (number, optional): Maximum price, in euro.
- `price_min` (number, optional): Minimum price, in euro.
- `in_stock_only` (boolean, optional): True to hide the items that are out of stock online.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products Boots states for this search.
- `filters` (array, required): The filters offered for this search. Pass group:value back in filters.
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The page of its own that Boots opens for this term instead of results. Null when it opens the results.

## FAQ

### What does "Search Boots Ireland products" do?

Search Boots Ireland (boots.ie) by free-text query, with the site's own filters (brand, category, rating, promotions and the product attributes of its left column, as group:value), a price range, a switch that hides out of stock items, and the sort order. Returns one page of up to 48 products with the total count, the filters offered for this search with their counts, and for each product its URL, name, brand, price in euro, the price before a discount and the saving, the unit price, the code to type or the Advantage Card offer to pay less, rating and review count, picture, promotion texts and stock. Boots sends some terms to a page of its own: a listing page (for example "sale") then gives its products; for a brand or campaign page (for example "no7"), Boots' search results for the term are returned; redirected_to gives the page in both cases. A term that Boots answers only with such a page (for example "chanel") is refused with an error that gives the page. A search with no match returns an empty list. Prices and delivery are for Ireland.

### How do I automatically search Boots Ireland products on boots.ie?

Ask an AI agent connected to Reduck to run reduck/boots.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/search-products

### Is there a boots.ie API to search Boots Ireland products?

You do not need one. "Search Boots Ireland products" drives the real boots.ie pages in a browser, so it works whether or not boots.ie offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min, in_stock_only.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page, redirected_to.

### Do I need to be logged in to boots.ie?

No. It only uses pages of boots.ie that are reachable without signing in.

### Does it change anything on boots.ie, or only read data?

It only reads. It looks things up on boots.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.ie/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.ie/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.ie/search-products
