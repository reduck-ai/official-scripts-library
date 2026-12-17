# Search T-Mobile products

Automatically search T-Mobile products on t-mobile.com. Search the products of T-Mobile's site search (t-mobile.com/search) by free-text query, in its Devices tab (phones, tablets, watches, hotspots) or its Accessories tab, with the site's sort (relevance, price low to high or high to low, customer rating), one page of 27 results at a time as its More results button loads them. Returns query, category, sort, page, total_results, has_next_page, the tab counts, and items: SKU and family code, name, brand, type, price and price before discount in USD, rating and review count, colours, promotion name, product URL and picture.

- Site: t-mobile.com
- Address: `reduck/t-mobile.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/t-mobile.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Page of `limit` results. 1 for the first.
- `sort` (string, optional): Sort order the site offers: relevance, price-asc (low to high), price-desc (high to low), rating (customer rating).
- `limit` (integer, optional): Results per page (the site shows 27).
- `category` (string, optional): Tab of the search results: devices (phones, tablets, watches, hotspots) or accessories.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required): The page returned.
- `sort` (string, required): The sort applied.
- `items` (array, required): The products of the page, in the site's order.
- `limit` (integer, required): Results per page.
- `query` (string, required): The query searched.
- `category` (string, required): The tab read.
- `currency` (string, required): Currency of every price: USD.
- `has_next_page` (boolean, required): True when a later page has more results.
- `tabs` (array, optional): Result counts per tab of the search, as the site gives them (devices, accessories, plans, support...).
- `total_results` (integer | null, optional): Number of results the site counts in this tab.

## FAQ

### What does "Search T-Mobile products" do?

Search the products of T-Mobile's site search (t-mobile.com/search) by free-text query, in its Devices tab (phones, tablets, watches, hotspots) or its Accessories tab, with the site's sort (relevance, price low to high or high to low, customer rating), one page of 27 results at a time as its More results button loads them. Returns query, category, sort, page, total_results, has_next_page, the tab counts, and items: SKU and family code, name, brand, type, price and price before discount in USD, rating and review count, colours, promotion name, product URL and picture.

### How do I automatically search T-Mobile products on t-mobile.com?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/search-products

### Is there a t-mobile.com API to search T-Mobile products?

You do not need one. "Search T-Mobile products" drives the real t-mobile.com pages in a browser, so it works whether or not t-mobile.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, category.

### What does it return?

It returns url, page, sort, tabs, items, limit, query, category, currency, has_next_page, total_results.

### Do I need to be logged in to t-mobile.com?

No. It only uses pages of t-mobile.com that are reachable without signing in.

### Does it change anything on t-mobile.com, or only read data?

It only reads. It looks things up on t-mobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/t-mobile.com/search-products
