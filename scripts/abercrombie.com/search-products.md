# Search Abercrombie & Fitch products

Automatically search Abercrombie & Fitch products on abercrombie.com. Search abercrombie.com (US store) by free-text query, with the site's sort order and paging. Returns one page of results (48 a page by default): each product's id, URL, name, price and price before a discount in US dollars, the site's price line ("Was $90, now $76.50"), badges ("Top Rated"), short descriptor, colours, department and pictures, plus the total count, the page count and the sort options the site offers. A search with no match returns an empty list.

- Site: abercrombie.com
- Address: `reduck/abercrombie.com/search-products`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abercrombie.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. total_pages says when to stop.
- `sort` (string, optional): Sort order: bestmatch (Featured, the default), newest, pricelow2high, pricehigh2low, avgrating (Customer Ratings), metricorderedunits (Best Selling).
- `limit` (integer, optional): Results a page, as the site's rows (48 on the site).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `sort_options` (array, optional)
- `suggested_query` (string | null, optional)

## FAQ

### What does "Search Abercrombie & Fitch products" do?

Search abercrombie.com (US store) by free-text query, with the site's sort order and paging. Returns one page of results (48 a page by default): each product's id, URL, name, price and price before a discount in US dollars, the site's price line ("Was $90, now $76.50"), badges ("Top Rated"), short descriptor, colours, department and pictures, plus the total count, the page count and the sort options the site offers. A search with no match returns an empty list.

### How do I automatically search Abercrombie & Fitch products on abercrombie.com?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products

### Is there a abercrombie.com API to search Abercrombie & Fitch products?

You do not need one. "Search Abercrombie & Fitch products" drives the real abercrombie.com pages in a browser, so it works whether or not abercrombie.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, items, query, currency, total_pages, sort_options, has_next_page, total_results, suggested_query.

### Do I need to be logged in to abercrombie.com?

No. It only uses pages of abercrombie.com that are reachable without signing in.

### Does it change anything on abercrombie.com, or only read data?

It only reads. It looks things up on abercrombie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abercrombie.com/search-products
