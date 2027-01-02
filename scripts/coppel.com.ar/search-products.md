# Search Coppel Argentina products

Automatically search Coppel Argentina products on coppel.com.ar. Search Coppel Argentina (coppel.com.ar), the store of appliances, electronics, phones, furniture, clothing and sneakers, by free text, 24 results a page, with the site's sort orders. Returns the total count, has_next_page and, for each product in stock, its id, link (the input of get-product), name, brand, price in Argentine pesos, the struck-through price before a discount, the discount for paying in one payment (coupon, never included in price), the low-stock label (availability), seller, picture and category. Cards show no rating or delivery line, so those fields are null: get-product gives the delivery. A search with no match returns an empty list. When the store sends a word to a page of its own, its link is in redirect.

- Site: coppel.com.ar
- Address: `reduck/coppel.com.ar/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "heladera".
- `page` (integer, optional): Result page, from 1.
- `sort` (string, optional): Sort order: relevance (default), orders_desc (most sold), price_asc, price_desc, name_asc, name_desc, release_desc (newest), discount_desc (biggest discount).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `redirect` (string | null, optional): The page the store sends this search to, when it has one.

## FAQ

### What does "Search Coppel Argentina products" do?

Search Coppel Argentina (coppel.com.ar), the store of appliances, electronics, phones, furniture, clothing and sneakers, by free text, 24 results a page, with the site's sort orders. Returns the total count, has_next_page and, for each product in stock, its id, link (the input of get-product), name, brand, price in Argentine pesos, the struck-through price before a discount, the discount for paying in one payment (coupon, never included in price), the low-stock label (availability), seller, picture and category. Cards show no rating or delivery line, so those fields are null: get-product gives the delivery. A search with no match returns an empty list. When the store sends a word to a page of its own, its link is in redirect.

### How do I automatically search Coppel Argentina products on coppel.com.ar?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/search-products

### Is there a coppel.com.ar API to search Coppel Argentina products?

You do not need one. "Search Coppel Argentina products" drives the real coppel.com.ar pages in a browser, so it works whether or not coppel.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, redirect, has_next_page, total_results.

### Do I need to be logged in to coppel.com.ar?

No. It only uses pages of coppel.com.ar that are reachable without signing in.

### Does it change anything on coppel.com.ar, or only read data?

It only reads. It looks things up on coppel.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com.ar/search-products
