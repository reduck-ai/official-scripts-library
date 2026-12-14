# VIOCOM Shop: search products

Automatically search products on shop.viocom.gmbh. Searches the VIOCOM IT shop (shop.viocom.gmbh) and returns one page of products (24 a page) with gross and net prices, price before a discount, availability and picture, in the sort the site offers. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

- Site: shop.viocom.gmbh
- Address: `reduck/shop.viocom.gmbh/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shop.viocom.gmbh/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/search-products
```

## Input

- `query` (string, required): The search text, e.g. "thinkpad".
- `page` (integer, optional): The page of results to read (24 products a page).
- `sort` (string, optional): The sort the site offers.
- `limit` (integer, optional): The most items to return from the page.

## Output

- `page` (integer, optional): The page read.
- `sort` (string, optional): The sort used.
- `items` (array, optional): The products of the page, in the site's order.
- `query` (string, optional): The search text.
- `page_count` (integer, optional): The number of result pages the pager offers.

## FAQ

### What does "VIOCOM Shop: search products" do?

Searches the VIOCOM IT shop (shop.viocom.gmbh) and returns one page of products (24 a page) with gross and net prices, price before a discount, availability and picture, in the sort the site offers. Run it on a managed browser with a proxy in Germany (browser: "cloud", country: "DE").

### How do I automatically search products on shop.viocom.gmbh?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/search-products

### Is there a shop.viocom.gmbh API to search products?

You do not need one. "VIOCOM Shop: search products" drives the real shop.viocom.gmbh pages in a browser, so it works whether or not shop.viocom.gmbh offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns page, sort, items, query, page_count.

### Do I need to be logged in to shop.viocom.gmbh?

No. It only uses pages of shop.viocom.gmbh that are reachable without signing in.

### Does it change anything on shop.viocom.gmbh, or only read data?

It only reads. It looks things up on shop.viocom.gmbh and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shop.viocom.gmbh/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shop.viocom.gmbh/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shop.viocom.gmbh/search-products
