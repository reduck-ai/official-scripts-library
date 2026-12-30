# Search Boots products

Automatically search Boots products on boots.com. Search Boots (boots.com, UK) by free-text query, with Boots' own filters (brand, category, rating, promotions and the product attributes of its left column, as group:value), a price range, a switch that hides out of stock items, and the sort order. Returns one page of up to 48 products with the total count, the filters offered for this search with their counts, and for each product its URL, name, brand, price in GBP, the price before a discount and its label ("Was", "Worth" or "RRP"), the saving, the unit price, the code to type to pay less, promotion texts, rating and review count, picture and stock. Boots sends some terms to a page of its own (for example "soltan"): the products of that page are returned when it lists some, else Boots' search results for the term; redirected_to gives the page. A term that Boots answers only with such a page is refused with an error that gives the page. A search with no match returns an empty list. Prices and delivery are for the UK, the only country boots.com delivers to.

- Site: boots.com
- Address: `reduck/boots.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boots.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Boots' search box.
- `page` (integer, optional): Page of results, 48 products each. has_next_page says when to stop.
- `sort` (string, optional): Boots' sort order: mostRelevant (the default), priceLowToHigh, priceHighToLow, topRated, bestSeller, newest.
- `limit` (integer, optional): Return at most this many products of the page.
- `filters` (array, optional): Filters of Boots' left column, each as group:value, from the filters this script returns for the same query (for example "brand:Boots" or "roundedReviewScore:4"). Values of one group are alternatives; different groups all apply.
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `in_stock_only` (boolean, optional): True to hide the items that are out of stock online.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products Boots states for this search.
- `filters` (array, required): The filters Boots offers for this search. Pass group:value back in filters.
- `currency` (string, required): ISO 4217 code of every price: GBP.
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The page of its own that Boots opens for this term instead of results. Null when it opens the results.

## FAQ

### What does "Search Boots products" do?

Search Boots (boots.com, UK) by free-text query, with Boots' own filters (brand, category, rating, promotions and the product attributes of its left column, as group:value), a price range, a switch that hides out of stock items, and the sort order. Returns one page of up to 48 products with the total count, the filters offered for this search with their counts, and for each product its URL, name, brand, price in GBP, the price before a discount and its label ("Was", "Worth" or "RRP"), the saving, the unit price, the code to type to pay less, promotion texts, rating and review count, picture and stock. Boots sends some terms to a page of its own (for example "soltan"): the products of that page are returned when it lists some, else Boots' search results for the term; redirected_to gives the page. A term that Boots answers only with such a page is refused with an error that gives the page. A search with no match returns an empty list. Prices and delivery are for the UK, the only country boots.com delivers to.

### How do I automatically search Boots products on boots.com?

Ask an AI agent connected to Reduck to run reduck/boots.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products

### Is there a boots.com API to search Boots products?

You do not need one. "Search Boots products" drives the real boots.com pages in a browser, so it works whether or not boots.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min, in_stock_only.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page, redirected_to.

### Do I need to be logged in to boots.com?

No. It only uses pages of boots.com that are reachable without signing in.

### Does it change anything on boots.com, or only read data?

It only reads. It looks things up on boots.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boots.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boots.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boots.com/search-products
