# Search Tractor Supply products

Automatically search Tractor Supply products on tractorsupply.com. Search Tractor Supply (tractorsupply.com) by free-text query. Returns one page of 48 results in the order the site shows them: total_results, total_pages, has_next_page, the store whose prices and stock apply, the filters the site shows with their counts, and items (product_id, sku, name, brand, url, image_url, price, price_min, price_max, price_per_unit, rating, review_count, availability, badge, has_variants, pickup_available, delivery_available, same_day_delivery_available). Prices are in US dollars. When the site corrects or shortens the query, corrected_query or relaxed_query says so. Filters, sort orders and sponsored listings are not offered. A page past the last one is refused with an error.

- Site: tractorsupply.com
- Address: `reduck/tractorsupply.com/search-products`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tractorsupply.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "dog food".
- `page` (integer, optional): Result page, 48 results each. total_pages in the result says how far the site goes.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `store_id` (string | null, optional): The Tractor Supply store whose prices and stock apply.
- `redirect_url` (string | null, optional): The page the site sends this query to, when it sends it to a page of its own.
- `relaxed_query` (string | null, optional): The shorter query the site searched for, when the full query matched nothing.
- `corrected_query` (string | null, optional): The spelling the site searched for instead, when it corrected the query.

## FAQ

### What does "Search Tractor Supply products" do?

Search Tractor Supply (tractorsupply.com) by free-text query. Returns one page of 48 results in the order the site shows them: total_results, total_pages, has_next_page, the store whose prices and stock apply, the filters the site shows with their counts, and items (product_id, sku, name, brand, url, image_url, price, price_min, price_max, price_per_unit, rating, review_count, availability, badge, has_variants, pickup_available, delivery_available, same_day_delivery_available). Prices are in US dollars. When the site corrects or shortens the query, corrected_query or relaxed_query says so. Filters, sort orders and sponsored listings are not offered. A page past the last one is refused with an error.

### How do I automatically search Tractor Supply products on tractorsupply.com?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/search-products

### Is there a tractorsupply.com API to search Tractor Supply products?

You do not need one. "Search Tractor Supply products" drives the real tractorsupply.com pages in a browser, so it works whether or not tractorsupply.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, facets, store_id, total_pages, redirect_url, has_next_page, relaxed_query, total_results, corrected_query.

### Do I need to be logged in to tractorsupply.com?

No. It only uses pages of tractorsupply.com that are reachable without signing in.

### Does it change anything on tractorsupply.com, or only read data?

It only reads. It looks things up on tractorsupply.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tractorsupply.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tractorsupply.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tractorsupply.com/search-products
