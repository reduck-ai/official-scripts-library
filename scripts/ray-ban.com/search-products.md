# Search Ray-Ban products

Automatically search Ray-Ban products on ray-ban.com. Search the Ray-Ban US store by keyword and get 24 products a page with price, colours, shape and stock.

- Site: ray-ban.com
- Address: `reduck/ray-ban.com/search-products`
- Updated: 2026-12-05 (v6)
- Author: Reduck AI (reduck)

## About

Use it to find a frame and compare prices. Each product gives a product number to pass to Get Ray-Ban product or Add to Ray-Ban bag. The answer also gives the total number of results and whether another page follows. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ray-ban.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "aviator" or "wayfarer polarized".
- `page` (integer, optional): Page of results, 24 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Ray-Ban products" do?

Search the Ray-Ban US store (ray-ban.com/usa) by keywords, 24 products a page, in the site's own order: for each product its product number (pass it to Get Ray-Ban product or Add to Ray-Ban bag), model name, model code, SKU, link, current price and the struck-through price in US dollars, promotion badge, frame and lens colour, frame shape, polarized flag, size, stock and image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Ray-Ban products on ray-ban.com?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/search-products

### Is there a ray-ban.com API to search Ray-Ban products?

You do not need one. "Search Ray-Ban products" drives the real ray-ban.com pages in a browser, so it works whether or not ray-ban.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to ray-ban.com?

No. It only uses pages of ray-ban.com that are reachable without signing in.

### Does it change anything on ray-ban.com, or only read data?

It only reads. It looks things up on ray-ban.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ray-ban.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ray-ban.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ray-ban.com/search-products
