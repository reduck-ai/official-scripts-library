# Search Academy products

Automatically search Academy products on academy.com. Search Academy Sports + Outdoors (academy.com, US) by free-text query, with the site's sort orders and its filters (product type, brand, color, deals, price band and the product's own attributes). Returns one page of about 30 products in the site's order: product link name (the id Get Academy product takes), part number (the id Get Academy product reviews takes), name, brand, link, image, price range in US dollars, the site's price notes (for example a lower price shown in the cart), rating, review count, color count and free shipping, plus the total count, page count, has_next_page and the filters the site offers, each value with its count and the string to pass back. A query that matches nothing can still list products the site finds close to it. Works on a managed browser without a proxy.

- Site: academy.com
- Address: `reduck/academy.com/search-products`
- Updated: 2026-11-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/academy.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/academy.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, from 1. page_count and has_next_page say when to stop.
- `sort` (any, optional): The site's sort orders.
- `filters` (array, optional): Filters to apply, each as <filter id>:<value>, taken from the filters a search returns (for example "facet_Brand:Yeti" or "facet_Price:20 TO 49.99").

## Output

- `page` (integer, required)
- `items` (array, required): The products of the page, in the site's order.
- `query` (string, required)
- `filters` (array, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The site's count of products for the search and filters.
- `suggested_terms` (array, required): The terms the site says it searched instead, when it corrected the query. A query that matches nothing can still list products the site finds close to it.
- `landing_page_url` (string | null, required): The category or brand page the site opens instead of results for some queries. Then items is empty. Null otherwise.

## FAQ

### What does "Search Academy products" do?

Search Academy Sports + Outdoors (academy.com, US) by free-text query, with the site's sort orders and its filters (product type, brand, color, deals, price band and the product's own attributes). Returns one page of about 30 products in the site's order: product link name (the id Get Academy product takes), part number (the id Get Academy product reviews takes), name, brand, link, image, price range in US dollars, the site's price notes (for example a lower price shown in the cart), rating, review count, color count and free shipping, plus the total count, page count, has_next_page and the filters the site offers, each value with its count and the string to pass back. A query that matches nothing can still list products the site finds close to it. Works on a managed browser without a proxy.

### How do I automatically search Academy products on academy.com?

Ask an AI agent connected to Reduck to run reduck/academy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/search-products

### Is there a academy.com API to search Academy products?

You do not need one. "Search Academy products" drives the real academy.com pages in a browser, so it works whether or not academy.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns page, items, query, filters, page_count, has_next_page, total_results, suggested_terms, landing_page_url.

### Do I need to be logged in to academy.com?

No. It only uses pages of academy.com that are reachable without signing in.

### Does it change anything on academy.com, or only read data?

It only reads. It looks things up on academy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/academy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/academy.com/search-products
