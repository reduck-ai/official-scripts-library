# Search Croma products

Automatically search Croma products on croma.com. Search Croma (India) by keywords and get 21 products a page with price in rupees, discount and rating.

- Site: croma.com
- Address: `reduck/croma.com/search-products`
- Updated: 2026-12-21 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find and compare electronics on Croma. Each product gives its code, name, brand, price, struck-through price, offer text and review count. Pass the code to Get Croma product or Add to Croma cart. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/search-products
```

## Input

- `page` (integer, required): Result page, 1 for the first.
- `query` (string, required): Keywords, e.g. earbuds.
- `zipCode` (string, optional): The shopper's pincode in India (6 digits, e.g. 110001), as Croma's location picker takes it. Omit for Croma's default.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Croma products" do?

Search Croma (croma.com, India) by keywords, 21 products a page, in the store's own order: for each product its code (pass it to Get Croma product or Add to Croma cart), name, link, brand, price and struck-through price in rupees, discount, rating and review count, offer text and image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Croma products on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/search-products

### Is there a croma.com API to search Croma products?

You do not need one. "Search Croma products" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Required: query, page. Optional: zipCode.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It only reads. It looks things up on croma.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/search-products
