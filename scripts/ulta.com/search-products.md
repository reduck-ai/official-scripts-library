# Search Ulta Beauty products

Automatically search Ulta Beauty products on ulta.com. Search Ulta Beauty (ulta.com) by free text and get one page of results, up to 64 products and the sponsored products the page shows. For each product you get the product id, the sku id of the shade or size the card shows, the link, the name, the brand, the price as shown (a range when shades or sizes differ) with its low and high values, the regular price when on sale, the rating, the review count, the number of shades or sizes, the badge and the sponsored flag. Sort by relevance, best sellers, price, new arrivals or top rated. A query with no match returns an empty list and a total of 0. A page past the last one returns an empty list. When Ulta Beauty sends a query to a brand or category page instead of a result list, the list is empty and redirect_url gives that page.

- Site: ulta.com
- Address: `reduck/ulta.com/search-products`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ulta.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ulta.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "lipstick".
- `page` (integer, optional): Results page, 64 items per page. Stop when has_next_page is false.
- `sort` (string, optional): Sort order. Omit for the site's default order.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `sort` (string | null, optional)
- `total_count` (integer | null, optional): Number of results the site states; null when the search went to another page.
- `redirect_url` (string | null, optional): Page Ulta Beauty sends this query to (a brand or category page) instead of a result list; items is then empty.

## FAQ

### What does "Search Ulta Beauty products" do?

Search Ulta Beauty (ulta.com) by free text and get one page of results, up to 64 products and the sponsored products the page shows. For each product you get the product id, the sku id of the shade or size the card shows, the link, the name, the brand, the price as shown (a range when shades or sizes differ) with its low and high values, the regular price when on sale, the rating, the review count, the number of shades or sizes, the badge and the sponsored flag. Sort by relevance, best sellers, price, new arrivals or top rated. A query with no match returns an empty list and a total of 0. A page past the last one returns an empty list. When Ulta Beauty sends a query to a brand or category page instead of a result list, the list is empty and redirect_url gives that page.

### How do I automatically search Ulta Beauty products on ulta.com?

Ask an AI agent connected to Reduck to run reduck/ulta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/search-products

### Is there a ulta.com API to search Ulta Beauty products?

You do not need one. "Search Ulta Beauty products" drives the real ulta.com pages in a browser, so it works whether or not ulta.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, total_count, redirect_url, has_next_page.

### Do I need to be logged in to ulta.com?

No. It only uses pages of ulta.com that are reachable without signing in.

### Does it change anything on ulta.com, or only read data?

It only reads. It looks things up on ulta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ulta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ulta.com/search-products
