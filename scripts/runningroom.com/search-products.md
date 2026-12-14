# Search Running Room products

Automatically search Running Room products on runningroom.com. Search the Running Room Canada store by keywords and get 24 products a page.

- Site: runningroom.com
- Address: `reduck/runningroom.com/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find running gear and compare prices. For each product you get its key, SKU, name, link, price range and sale price in Canadian dollars, stock, image, colours and sizes. It also gives the total number of results and whether another page follows. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/runningroom.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/runningroom.com/search-products
```

## Input

- `page` (integer, required): Result page, 1 for the first.
- `query` (string, required): Keywords, e.g. socks.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Running Room products" do?

Search the Running Room Canada store (ca.shop.runningroom.com) by keywords, 24 products a page, in the store's order of relevance: for each product its key (pass it to Get Running Room product or Add to Running Room cart), SKU, name, link, lowest and highest price and price before a sale in Canadian dollars, whether it is in stock, image and its options (colours, sizes), plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Running Room products on runningroom.com?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/search-products

### Is there a runningroom.com API to search Running Room products?

You do not need one. "Search Running Room products" drives the real runningroom.com pages in a browser, so it works whether or not runningroom.com offers an API for this.

### What information do I need to provide?

Required: query, page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to runningroom.com?

No. It only uses pages of runningroom.com that are reachable without signing in.

### Does it change anything on runningroom.com, or only read data?

It only reads. It looks things up on runningroom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/runningroom.com/search-products
