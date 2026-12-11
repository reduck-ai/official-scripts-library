# Search Insight products

Automatically search Insight products on insight.com. Search the products of Insight (insight.com, US) by free-text query, 50 per page as the results page shows them, in the site's order or by price (low to high, high to low). Each product has its Insight part number and link, manufacturer part number, title, brand, category, image, the Insight price and the list price in US dollars, and the availability as the site records it. Returns the total number of results, the filters the results page offers with their values and counts, and next_page (null on the last page). A query with no match returns an empty list.

- Site: insight.com
- Address: `reduck/insight.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/insight.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/insight.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example a product name, a brand or a part number.
- `page` (integer, optional): Results page, from 1; pass next_page from the previous answer.
- `sort` (string, optional): relevance (the site's best match), price_asc (price low to high) or price_desc (price high to low).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_results` (integer, required)
- `url` (string, optional)
- `filters` (array, optional)
- `next_page` (integer | null, optional): Pass it as page for the next results; null on the last page.

## FAQ

### What does "Search Insight products" do?

Search the products of Insight (insight.com, US) by free-text query, 50 per page as the results page shows them, in the site's order or by price (low to high, high to low). Each product has its Insight part number and link, manufacturer part number, title, brand, category, image, the Insight price and the list price in US dollars, and the availability as the site records it. Returns the total number of results, the filters the results page offers with their values and counts, and next_page (null on the last page). A query with no match returns an empty list.

### How do I automatically search Insight products on insight.com?

Ask an AI agent connected to Reduck to run reduck/insight.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/search-products

### Is there a insight.com API to search Insight products?

You do not need one. "Search Insight products" drives the real insight.com pages in a browser, so it works whether or not insight.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, filters, next_page, total_results.

### Do I need to be logged in to insight.com?

No. It only uses pages of insight.com that are reachable without signing in.

### Does it change anything on insight.com, or only read data?

It only reads. It looks things up on insight.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/insight.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/insight.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/insight.com/search-products
