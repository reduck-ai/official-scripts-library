# Search Tira products

Automatically search Tira products on tirabeauty.com. Search Tira beauty products and get price in rupees, discount, rating and stock.

- Site: tirabeauty.com
- Address: `reduck/tirabeauty.com/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Use it to compare beauty products on tirabeauty.com, in India. You get 12 products per page, with brand, shade, image, and the total number of results and pages. Words with no exact match still give close matches. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tirabeauty.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box, e.g. "vitamin c serum".
- `page` (integer, optional): The results page to return, from 1. Each page has 12 products.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, required): The number of results pages, at 12 products a page.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the site found for the query, on all pages.

## FAQ

### What does "Search Tira products" do?

Search Tira (tirabeauty.com, India) beauty products by keyword, one results page of 12 products at a time. Gives each product's id, slug, name, link, brand, shade, price and regular price in Indian rupees, discount, rating, review count, image and stock flag, with the total number of results and pages. A query of symbols only, or a page after the last one, gives an empty items list. Words that match nothing exactly still give close matches. The site can change the total between pages.

### How do I automatically search Tira products on tirabeauty.com?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/search-products

### Is there a tirabeauty.com API to search Tira products?

You do not need one. "Search Tira products" drives the real tirabeauty.com pages in a browser, so it works whether or not tirabeauty.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to tirabeauty.com?

No. It only uses pages of tirabeauty.com that are reachable without signing in.

### Does it change anything on tirabeauty.com, or only read data?

It only reads. It looks things up on tirabeauty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tirabeauty.com/search-products
