# Search Americanas products

Automatically search Americanas products on americanas.com.br. Search Americanas (americanas.com.br) by free text, with the store's sort orders and its filters (department, category, brand, seller, price), for a Brazilian postcode (CEP) when zipCode gives one. Returns one page of results (12, or 24 in some categories) with the total count, the filters available for this search with their values, and for each product its SKU id, name, URL, brand, price (the first price the card shows, the Pix price when there is one, null when it is sold out), the coupon the card shows (for example "cupom SONO10", a code to type in the basket; null when none), list price, discount, currency, images, stock, rating and review count, condition label, tags, and whether it is sponsored. With zipCode, the results are those of that place: ships_to names the postcode, and availability and delivery give the pickup and delivery tags of the card. Cards give no delivery price for a place, so shipping_price is null: get-product gives it. Prices are in Brazilian reais. When the store answers a search with a category or a landing page (for example "fone de ouvido"), the products of that page are returned and redirect gives its path. A search with no match returns an empty list. A postcode the store does not know is refused.

- Site: americanas.com.br
- Address: `reduck/americanas.com.br/search-products`
- Updated: 2026-12-27 (v10)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanas.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 12 products a page.
- `sort` (string, optional): Sort order: score_desc (most relevant, the default), orders_desc (best sellers), price_asc, price_desc, release_desc (newest), discount_desc (biggest discount), name_asc, name_desc.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "brand:jbl", "sellername:jbl-oficial" or "category-2:fone-de-ouvido".
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: the results, their price, stock and delivery tags are then those for that place. Without it the page names no place.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)
- `redirect` (string | null, optional): The path of the category page the store answered the search with, null when it answered with search results.

## FAQ

### What does "Search Americanas products" do?

Search Americanas (americanas.com.br) by free text, with the store's sort orders and its filters (department, category, brand, seller, price), for a Brazilian postcode (CEP) when zipCode gives one. Returns one page of results (12, or 24 in some categories) with the total count, the filters available for this search with their values, and for each product its SKU id, name, URL, brand, price (the first price the card shows, the Pix price when there is one, null when it is sold out), the coupon the card shows (for example "cupom SONO10", a code to type in the basket; null when none), list price, discount, currency, images, stock, rating and review count, condition label, tags, and whether it is sponsored. With zipCode, the results are those of that place: ships_to names the postcode, and availability and delivery give the pickup and delivery tags of the card. Cards give no delivery price for a place, so shipping_price is null: get-product gives it. Prices are in Brazilian reais. When the store answers a search with a category or a landing page (for example "fone de ouvido"), the products of that page are returned and redirect gives its path. A search with no match returns an empty list. A postcode the store does not know is refused.

### How do I automatically search Americanas products on americanas.com.br?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/search-products

### Is there a americanas.com.br API to search Americanas products?

You do not need one. "Search Americanas products" drives the real americanas.com.br pages in a browser, so it works whether or not americanas.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, redirect, total_count, has_next_page.

### Do I need to be logged in to americanas.com.br?

No. It only uses pages of americanas.com.br that are reachable without signing in.

### Does it change anything on americanas.com.br, or only read data?

It only reads. It looks things up on americanas.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanas.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanas.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanas.com.br/search-products
