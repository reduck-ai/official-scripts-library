# Search Vitacost products

Automatically search Vitacost products on vitacost.com. Search the vitacost.com catalogue by keyword, one page of 32 results at a time in the store's best-selling order, with price, rating, brand and stock for each product.

- Site: vitacost.com
- Address: `reduck/vitacost.com/search-products`
- Updated: 2026-11-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/vitacost.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/vitacost.com/search-products
```

## Input

- `query` (string, required): Search words, as typed in the vitacost.com search box.
- `page` (integer, optional): Results page, 32 products per page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Vitacost products" do?

Search the vitacost.com catalogue by keyword, one page of 32 results at a time in the store's best-selling order, with price, rating, brand and stock for each product.

### How do I automatically search Vitacost products on vitacost.com?

Ask an AI agent connected to Reduck to run reduck/vitacost.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vitacost.com/search-products

### Is there a vitacost.com API to search Vitacost products?

You do not need one. "Search Vitacost products" drives the real vitacost.com pages in a browser, so it works whether or not vitacost.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to vitacost.com?

No. It only uses pages of vitacost.com that are reachable without signing in.

### Does it change anything on vitacost.com, or only read data?

It only reads. It looks things up on vitacost.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/vitacost.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/vitacost.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/vitacost.com/search-products
