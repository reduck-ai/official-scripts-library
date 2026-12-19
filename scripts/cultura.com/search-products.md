# Search Cultura products

Automatically search Cultura products on cultura.com. Search the Cultura store by keyword and get the matching products.

- Site: cultura.com
- Address: `reduck/cultura.com/search-products`
- Updated: 2026-12-18 (v8)
- Author: Reduck AI (reduck)

## About

Use it to find products on cultura.com from a few words. The results come from the site's own search. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultura.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultura.com/search-products
```

## Input

- `query` (string, required): Search words, e.g. "harry potter".
- `page` (integer, optional): Results page, 60 products per page as on the site.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: EUR.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Cultura products" do?

Search cultura.com by keyword, as the site's results page shows it: 60 products per page, each with its name, link, id, picture, the price its card shows (Cultura's or a partner seller's), struck price, flag, stock line, rating and review count. A search with no match returns an empty list. On a cloud browser, run it from France (country "FR", or a French phone): other cloud browsers do not get the page. When Cultura refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Cultura products on cultura.com?

Ask an AI agent connected to Reduck to run reduck/cultura.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/search-products

### Is there a cultura.com API to search Cultura products?

You do not need one. "Search Cultura products" drives the real cultura.com pages in a browser, so it works whether or not cultura.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to cultura.com?

No. It only uses pages of cultura.com that are reachable without signing in.

### Does it change anything on cultura.com, or only read data?

It only reads. It looks things up on cultura.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultura.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultura.com/search-products
