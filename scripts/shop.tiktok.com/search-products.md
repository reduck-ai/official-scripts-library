# Search TikTok Shop products

Automatically search TikTok Shop products on shop.tiktok.com. Search the TikTok Shop US store (shop.tiktok.com/us) for products by keyword and return the first page of results (usually 18 to 30) in TikTok Shop's order, with name, link, price in USD, list price when discounted, rating, review count, items sold, shop name and image, plus has_more. Works signed out. TikTok Shop matches loosely: a query nothing matches still returns other products, and results can be reordered between runs.

- Site: shop.tiktok.com
- Address: `reduck/shop.tiktok.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.tiktok.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/search-products
```

## Input

- `query` (string, required): Words to search for, e.g. "phone case".

## Output

- `query` (string, required)
- `has_more` (boolean, required)
- `products` (array, required)

## FAQ

### What does "Search TikTok Shop products" do?

Search the TikTok Shop US store (shop.tiktok.com/us) for products by keyword and return the first page of results (usually 18 to 30) in TikTok Shop's order, with name, link, price in USD, list price when discounted, rating, review count, items sold, shop name and image, plus has_more. Works signed out. TikTok Shop matches loosely: a query nothing matches still returns other products, and results can be reordered between runs.

### How do I automatically search TikTok Shop products on shop.tiktok.com?

Ask an AI agent connected to Reduck to run reduck/shop.tiktok.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/search-products

### Is there a shop.tiktok.com API to search TikTok Shop products?

You do not need one. "Search TikTok Shop products" drives the real shop.tiktok.com pages in a browser, so it works whether or not shop.tiktok.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns query, has_more, products.

### Do I need to be logged in to shop.tiktok.com?

No. It only uses pages of shop.tiktok.com that are reachable without signing in.

### Does it change anything on shop.tiktok.com, or only read data?

It only reads. It looks things up on shop.tiktok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.tiktok.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.tiktok.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.tiktok.com/search-products
