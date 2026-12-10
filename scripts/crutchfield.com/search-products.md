# Search Crutchfield products

Automatically search Crutchfield products on crutchfield.com. Search Crutchfield.com by free-text query, one page of 20 results at a time, in one of the orders Crutchfield offers (most relevant, top sellers, new, specials, price, customer ratings), optionally narrowed by filters Crutchfield offers for the search (category, brand, rating, deals, availability, color and the product's features), whose values this script returns in filters. For each result: Crutchfield item number, title, subtitle, variation, link, image, brand, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, rating, review count and stock status. Also gives the total number of results and has_next_page; pass page for the next page. Crutchfield sends some queries elsewhere instead of showing results: to a product page or a brand page (then items is empty and redirect_url gives that page), or to the results of another query (then results_for and replaced_query say so).

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Order of the results, as Crutchfield's sort menu offers it.
- `filters` (array, optional): Filters to apply together, each by its value from filters of an earlier call for the same query, e.g. FFBrand|Sonos or AG_Deals|FFSavings.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required): The page returned.
- `items` (array, required): The results of this page, in page order.
- `query` (string, required): The query searched.
- `filters` (array, required): The filters Crutchfield offers for this search, with their values.
- `has_next_page` (boolean, required): True when more results come after this page.
- `sort` (string, optional): The order asked.
- `total` (integer | null, optional): Number of results Crutchfield states for the search and filters. It counts each variant (color, finish), so it can be larger than the number of results listed, where one result can group several variants.
- `currency` (string, optional): USD.
- `results_for` (string | null, optional): The query Crutchfield shows results for, from its results page; differs from query when Crutchfield replaced it.
- `redirect_url` (string | null, optional): When Crutchfield sent the search to a page that is not a results list (a product page, a brand page), that page; items is then empty. Else null.
- `replaced_query` (string | null, optional): When Crutchfield showed results for another query than the one asked (a suggestion, or no result for it), the query it replaced; else null.

## FAQ

### What does "Search Crutchfield products" do?

Search Crutchfield.com by free-text query, one page of 20 results at a time, in one of the orders Crutchfield offers (most relevant, top sellers, new, specials, price, customer ratings), optionally narrowed by filters Crutchfield offers for the search (category, brand, rating, deals, availability, color and the product's features), whose values this script returns in filters. For each result: Crutchfield item number, title, subtitle, variation, link, image, brand, price and price before a reduction (numbers and as the page writes them), savings label and the line under it, rating, review count and stock status. Also gives the total number of results and has_next_page; pass page for the next page. Crutchfield sends some queries elsewhere instead of showing results: to a product page or a brand page (then items is empty and redirect_url gives that page), or to the results of another query (then results_for and replaced_query say so).

### How do I automatically search Crutchfield products on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products

### Is there a crutchfield.com API to search Crutchfield products?

You do not need one. "Search Crutchfield products" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, total, filters, currency, results_for, redirect_url, has_next_page, replaced_query.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It only reads. It looks things up on crutchfield.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/search-products
