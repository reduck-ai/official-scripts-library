# Search CVS products

Automatically search CVS products on cvs.com. Search CVS shop products and get about 20 results per page with prices, deals and ratings.

- Site: cvs.com
- Address: `reduck/cvs.com/search-products`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to find and compare products from the CVS online shop. You get each product's id, name, link, brand, price, regular price, unit price, deal, rating, reviews count and image, with the total results and pages. A page can include one sponsored product. Pharmacy and prescription items are not in the results. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cvs.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cvs.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box, e.g. "vitamin c".
- `page` (integer, optional): The results page to return, from 1. Each page has about 20 products.
- `zipCode` (string, optional): A US ZIP code, e.g. "60614": the pickup and delivery lines are then for it, from the nearest CVS store with pickup, which ships_to names. Without it, the site picks the store for the browser's location.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, required): The number of results pages, at 20 products a page.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the site found for the query, on all pages.

## FAQ

### What does "Search CVS products" do?

Search CVS (cvs.com, US) shop products by keyword, one results page of about 20 products at a time; the site may add a few sponsored products to a page. Gives each product's id, name, link, brand, price, regular price when on sale, unit price, deal, coupon, pickup and delivery lines, rating, review count, image and number of variants, with the total number of results and pages. With a US ZIP code, the pickup and delivery lines are for the nearest store with pickup. A search with no match, or a page after the last one, gives an empty items list; a ZIP code with no store near it gives an error that says so. Pharmacy and prescription items are not part of these results.

### How do I automatically search CVS products on cvs.com?

Ask an AI agent connected to Reduck to run reduck/cvs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/search-products

### Is there a cvs.com API to search CVS products?

You do not need one. "Search CVS products" drives the real cvs.com pages in a browser, so it works whether or not cvs.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to cvs.com?

No. It only uses pages of cvs.com that are reachable without signing in.

### Does it change anything on cvs.com, or only read data?

It only reads. It looks things up on cvs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cvs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cvs.com/search-products
