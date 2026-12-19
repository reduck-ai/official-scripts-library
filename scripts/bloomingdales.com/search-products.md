# Search Bloomingdale's products

Automatically search Bloomingdale's products on bloomingdales.com. Search Bloomingdales.com by free-text query, one page at a time, in the sort the page offers (featured, new arrivals, best sellers, top rated, price): total results and pages, has_next_page, and for each product its id, name, brand, link, price and regular price in US dollars, the prices as Bloomingdale's writes them, the percent off, when the sale ends, badges, rating, review count and every picture of its card. A search that names a brand or a category returns the products of the page Bloomingdale's sends it to. A card shows no stock or delivery line: Get Bloomingdale's product gives them. A page past the last returns an empty list. Bloomingdale's serves browsers in the United States: callers must run it there. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: bloomingdales.com
- Address: `reduck/bloomingdales.com/search-products`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bloomingdales.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "towels".
- `page` (integer, optional): Page of results, 1 for the first.
- `sort` (string, optional): The order of the results, as the page's sort menu offers it: ORIGINAL (Featured, the default), NEW_ITEMS, BEST_SELLERS, TOP_RATED, PRICE_HIGH_TO_LOW, PRICE_LOW_TO_HIGH.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `sort` (string | null, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Bloomingdale's products" do?

Search Bloomingdales.com by free-text query, one page at a time, in the sort the page offers (featured, new arrivals, best sellers, top rated, price): total results and pages, has_next_page, and for each product its id, name, brand, link, price and regular price in US dollars, the prices as Bloomingdale's writes them, the percent off, when the sale ends, badges, rating, review count and every picture of its card. A search that names a brand or a category returns the products of the page Bloomingdale's sends it to. A card shows no stock or delivery line: Get Bloomingdale's product gives them. A page past the last returns an empty list. Bloomingdale's serves browsers in the United States: callers must run it there. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Bloomingdale's products on bloomingdales.com?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/search-products

### Is there a bloomingdales.com API to search Bloomingdale's products?

You do not need one. "Search Bloomingdale's products" drives the real bloomingdales.com pages in a browser, so it works whether or not bloomingdales.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, sort, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to bloomingdales.com?

No. It only uses pages of bloomingdales.com that are reachable without signing in.

### Does it change anything on bloomingdales.com, or only read data?

It only reads. It looks things up on bloomingdales.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bloomingdales.com/search-products
