# Search AJ Madison products

Automatically search AJ Madison products on ajmadison.com. Search ajmadison.com (US appliance store) by free text. Returns one page of results (24 a page) with total_results and total_pages, each with its model number (sku, which get-product takes), brand, series, name, price and the struck-through price before savings in US dollars, pictures, rating, review count, stock badge and the free delivery line. When AJ Madison answers a search with a category landing page that lists no products, the run fails with an error that gives that page's URL. When AJ Madison refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ajmadison.com
- Address: `reduck/ajmadison.com/search-products`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajmadison.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. a brand and series or a model number.
- `page` (integer, optional): Result page, 24 results a page. total_pages says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search AJ Madison products" do?

Search ajmadison.com (US appliance store) by free text. Returns one page of results (24 a page) with total_results and total_pages, each with its model number (sku, which get-product takes), brand, series, name, price and the struck-through price before savings in US dollars, pictures, rating, review count, stock badge and the free delivery line. When AJ Madison answers a search with a category landing page that lists no products, the run fails with an error that gives that page's URL. When AJ Madison refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search AJ Madison products on ajmadison.com?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/search-products

### Is there a ajmadison.com API to search AJ Madison products?

You do not need one. "Search AJ Madison products" drives the real ajmadison.com pages in a browser, so it works whether or not ajmadison.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, total_pages, total_results.

### Do I need to be logged in to ajmadison.com?

No. It only uses pages of ajmadison.com that are reachable without signing in.

### Does it change anything on ajmadison.com, or only read data?

It only reads. It looks things up on ajmadison.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajmadison.com/search-products
