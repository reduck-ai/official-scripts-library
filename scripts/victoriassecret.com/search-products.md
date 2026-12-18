# Search Victoria's Secret products

Automatically search Victoria's Secret products on victoriassecret.com. Search the Victoria's Secret US store by keywords and get prices in US dollars and ratings.

- Site: victoriassecret.com
- Address: `reduck/victoriassecret.com/search-products`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

You get 24 products a page, in the store's order, each with its link, name, price, struck-through price, rating, review count, number of colors and image. Use a product's link with the Get Victoria's Secret product script for full details. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/victoriassecret.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "pajama" or "push-up bra".
- `page` (integer, optional): Page of results, 24 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Victoria's Secret products" do?

Search the Victoria's Secret US store (victoriassecret.com/us) by keywords, 24 products a page, in the store's order: for each product its link (pass it to Get Victoria's Secret product), style number, style and colour ids, name, brand family, current price and struck-through price in US dollars, rating out of 5, review count, number of colours and image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Victoria's Secret products on victoriassecret.com?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/search-products

### Is there a victoriassecret.com API to search Victoria's Secret products?

You do not need one. "Search Victoria's Secret products" drives the real victoriassecret.com pages in a browser, so it works whether or not victoriassecret.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to victoriassecret.com?

No. It only uses pages of victoriassecret.com that are reachable without signing in.

### Does it change anything on victoriassecret.com, or only read data?

It only reads. It looks things up on victoriassecret.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/victoriassecret.com/search-products
