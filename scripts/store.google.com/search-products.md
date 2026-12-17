# Search Google Store products

Automatically search Google Store products on store.google.com. Search the Google Store US by keyword and get each product with its price, details and image.

- Site: store.google.com
- Address: `reduck/store.google.com/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find and compare products on the Google Store. You get every product of the result page, in order, with its name, link, price and struck-through price in US dollars, and details like storage and colours. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.google.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.google.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "pixel" or "nest cam".

## Output

- `items` (array, required)
- `query` (string, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Google Store products" do?

Search the Google Store US (store.google.com/us) by keywords: every product card of the store's one result page, in its order, with the product name (pass its slug to Get Google Store product or Add to Google Store cart), link, price and struck-through price in US dollars (price_from tells when the price is the lowest of its options, e.g. "From $749"), the card's detail lines (storage, colours, models) and image, plus the number of products listed. A search with no match gives an empty list.

### How do I automatically search Google Store products on store.google.com?

Ask an AI agent connected to Reduck to run reduck/store.google.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/search-products

### Is there a store.google.com API to search Google Store products?

You do not need one. "Search Google Store products" drives the real store.google.com pages in a browser, so it works whether or not store.google.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns items, query, total_results.

### Do I need to be logged in to store.google.com?

No. It only uses pages of store.google.com that are reachable without signing in.

### Does it change anything on store.google.com, or only read data?

It only reads. It looks things up on store.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.google.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.google.com/search-products
