# Search Reliance Digital products

Automatically search Reliance Digital products on reliancedigital.in. Search Reliance Digital and get each product's price in rupees, discount, rating and whether you can buy it.

- Site: reliancedigital.in
- Address: `reduck/reliancedigital.in/search-products`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find and compare electronics in India. You get 24 products per page, with the total number of results. Pass a product to Get Reliance Digital product or Add to Reliance Digital cart. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reliancedigital.in/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/search-products
```

## Input

- `page` (integer, required): Result page, 1 for the first.
- `query` (string, required): Keywords, e.g. earbuds.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Reliance Digital products" do?

Search Reliance Digital (reliancedigital.in, India) by keywords, 24 products a page, in the store's own order: for each product its slug (pass it to Get Reliance Digital product or Add to Reliance Digital cart), item id, name, link, brand, price and struck-through price in rupees, discount, rating, whether it can be bought, its sizes and an image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Reliance Digital products on reliancedigital.in?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/search-products

### Is there a reliancedigital.in API to search Reliance Digital products?

You do not need one. "Search Reliance Digital products" drives the real reliancedigital.in pages in a browser, so it works whether or not reliancedigital.in offers an API for this.

### What information do I need to provide?

Required: query, page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to reliancedigital.in?

No. It only uses pages of reliancedigital.in that are reachable without signing in.

### Does it change anything on reliancedigital.in, or only read data?

It only reads. It looks things up on reliancedigital.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reliancedigital.in/search-products
