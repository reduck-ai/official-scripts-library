# Search Xiaomi products

Automatically search Xiaomi products on mi.com. Search the Xiaomi UK store and get each product's price in pounds, rating, image and variants.

- Site: mi.com
- Address: `reduck/mi.com/search-products`
- Updated: 2026-12-10 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find and compare Xiaomi products in the UK. You get 24 products per page, with the total number of results. Pass a product to Get Xiaomi UK product or Add to Xiaomi UK cart. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mi.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mi.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "redmi buds".
- `page` (integer, optional): Page of results, 24 a page, from 1.
- `store` (string, optional): The Xiaomi store to search: uk (mi.com/uk, pounds), de (Germany), fr (France), it (Italy) or es (Spain), in euros.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `store` (string, optional)

## FAQ

### What does "Search Xiaomi products" do?

Search the Xiaomi store of the UK, Germany, France, Italy or Spain (mi.com/uk, /de, /fr, /it, /es; the UK by default) by keywords, 24 products a page, in the store's own order. For each product: its slug (give it with the same store to Get Xiaomi product), name, link, price range and recommended retail price in the store's currency (GBP or EUR), rating and review count, image, availability, the store's free-delivery tag when the card has it (shipping_price 0), and its variants (colours, versions) with item id, name and price. It also gives the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Xiaomi products on mi.com?

Ask an AI agent connected to Reduck to run reduck/mi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/search-products

### Is there a mi.com API to search Xiaomi products?

You do not need one. "Search Xiaomi products" drives the real mi.com pages in a browser, so it works whether or not mi.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, store.

### What does it return?

It returns page, items, query, store, has_next_page, total_results.

### Do I need to be logged in to mi.com?

No. It only uses pages of mi.com that are reachable without signing in.

### Does it change anything on mi.com, or only read data?

It only reads. It looks things up on mi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mi.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mi.com/search-products
