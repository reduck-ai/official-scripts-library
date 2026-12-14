# Search Sears products

Automatically search Sears products on sears.com. Search Sears by free-text query, with the sort and the filters of its results page (brand, offer, discount, condition, new arrivals, seller, shipping and the product's attributes), 48 results a page. Returns the products in items, each with its product id, title, brand, link, picture, price in USD with the price as shown, the regular price and savings when discounted, sale, clearance and free-shipping flags, deal label, rating and review count, category and sellers. Also returns the number of results Sears states, whether a next page exists (pass page to continue), and the filters the page offers with their value ids and counts. When Sears sends a broad query (such as television) to a category page, the results and their order are those of that page, and redirected_to_category names it. When nothing matches the query as typed, Sears searches a corrected query, which corrected_query names.

- Site: sears.com
- Address: `reduck/sears.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Page of 48 results, from 1. Continue while has_next_page is true.
- `sort` (string, optional): Sort order: ORIGINAL_SORT_ORDER (Recommended, the default), NEWEST, PRICE_LOW_TO_HIGH, PRICE_HIGH_TO_LOW, UNITS_HIGH_TO_LOW (Top seller), VIEWS_HIGH_TO_LOW (Most viewed), RATING_HIGH_TO_LOW. A query that Sears sends to a category page keeps the category's own order.
- `limit` (integer, optional): Return at most this many results of the page.
- `filters` (object, optional): Filters of the results page, as {filter name: [value ids]}, for example {"Brand": ["Samsung", "Apple"], "offer": ["Free Shipping"], "discount": ["20"]}. Names and value ids come from the filters of an earlier result of this script for the same query. Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the page offers for this search, with the number of results of each value. Pass a name and value ids back in filters.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Number of results the site states.
- `sort` (string | null, optional)
- `corrected_query` (string | null, optional): The query Sears searched instead, when it corrected it.
- `redirected_to_category` (string | null, optional): When Sears sends the query to a category page, its path (for example TVs & Electronics|Televisions); the results are those of that page.

## FAQ

### What does "Search Sears products" do?

Search Sears by free-text query, with the sort and the filters of its results page (brand, offer, discount, condition, new arrivals, seller, shipping and the product's attributes), 48 results a page. Returns the products in items, each with its product id, title, brand, link, picture, price in USD with the price as shown, the regular price and savings when discounted, sale, clearance and free-shipping flags, deal label, rating and review count, category and sellers. Also returns the number of results Sears states, whether a next page exists (pass page to continue), and the filters the page offers with their value ids and counts. When Sears sends a broad query (such as television) to a category page, the results and their order are those of that page, and redirected_to_category names it. When nothing matches the query as typed, Sears searches a corrected query, which corrected_query names.

### How do I automatically search Sears products on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/search-products

### Is there a sears.com API to search Sears products?

You do not need one. "Search Sears products" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, sort, items, query, filters, has_next_page, total_results, corrected_query, redirected_to_category.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It only reads. It looks things up on sears.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/search-products
