# Search Flying Tiger products

Automatically search Flying Tiger products on flyingtiger.com. Search Flying Tiger Copenhagen products by keyword and get names, prices and links.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Each page has 48 products, with the total number of results and pages. Prices are in the currency of the store for the country of the browser. Words that match nothing exactly still give close matches. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box, e.g. "mug".
- `page` (integer, optional): The results page to return, from 1. Each page has 48 products.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, required): The number of results pages, at 48 products a page.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the site found for the query, on all pages.

## FAQ

### What does "Search Flying Tiger products" do?

Search Flying Tiger Copenhagen (flyingtiger.com) products by keyword, one results page of 48 products at a time. Gives each product's id, handle, name, link, brand, price and regular price, currency and image, with the total number of results and pages. Prices are in the currency of the store for the country of the browser. A page after the last one gives an empty items list. Words that match nothing exactly still give close matches. The site can change the total between pages.

### How do I automatically search Flying Tiger products on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/search-products

### Is there a flyingtiger.com API to search Flying Tiger products?

You do not need one. "Search Flying Tiger products" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It only reads. It looks things up on flyingtiger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/search-products
