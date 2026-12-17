# Search Staples products

Automatically search Staples products on staples.com. Search the Staples catalogue by keyword and get one page of products with price, rating, brand and stock.

- Site: staples.com
- Address: `reduck/staples.com/search-products`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find and compare office supplies on Staples. Each product comes with its id, name, link, price, regular price and image. It reads one page of results at a time. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/staples.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/staples.com/search-products
```

## Input

- `query` (string, required): Search keywords, as typed in the Staples search box.
- `page` (integer, optional): Results page number, from 1.

## Output

- `page` (integer, optional)
- `items` (array, optional)
- `query` (string, optional)
- `total_pages` (integer | null, optional)
- `redirect_url` (string | null, optional): Set when Staples sends this search to a landing page (a category or brand page) instead of a list of results; items is then empty.
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search Staples products" do?

Search the Staples catalogue by keyword and read one page of results: id, name, link, price, regular price, rating, image, brand and stock for each product.

### How do I automatically search Staples products on staples.com?

Ask an AI agent connected to Reduck to run reduck/staples.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/search-products

### Is there a staples.com API to search Staples products?

You do not need one. "Search Staples products" drives the real staples.com pages in a browser, so it works whether or not staples.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, redirect_url, has_next_page, total_results.

### Do I need to be logged in to staples.com?

No. It only uses pages of staples.com that are reachable without signing in.

### Does it change anything on staples.com, or only read data?

It only reads. It looks things up on staples.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/staples.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/staples.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/staples.com/search-products
