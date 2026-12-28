# Search Cape Union Mart products

Automatically search Cape Union Mart products on capeunionmart.co.za. Search capeunionmart.co.za (South Africa) by free-text query, with the site's sort orders and the filters of its Filter panel, one page at a time. Returns query, page, total, has_next_page, url, currency (ZAR), redirect, the available filters (each value as group:value, to pass back in filters) and items: id (the product id that get-product takes), style_id, url, name, brand, color, colors, price, list_price (the struck-through price when reduced), coupon (what the shopper must do to pay less than price, in the card's words, e.g. BUY 2 SAVE R200; null when the card shows none), badges (every label of the card, e.g. New In, Save The Buck), images, and the fields availability, rating, review_count, condition, shipping_price, delivery and ships_to, which are null because the result cards do not show them. The site delivers in South Africa only and has no place picker, so the script takes no zipCode or country.

- Site: capeunionmart.co.za
- Address: `reduck/capeunionmart.co.za/search-products`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/capeunionmart.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: Most Relevant, Newest to Oldest, Price High to Low, Price Low to High, Product Name Z - A, Product Name A - Z.
- `limit` (integer, optional): Results per page (the site shows 48).
- `filters` (array, optional): Filters as group:value, from the filters field of an earlier search, e.g. "brand:K-Way Performance" or "gender:Unisex". Values of one group are alternatives; groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The count of results the page shows.
- `currency` (string, required): ZAR: South African rand, the R of the page.
- `has_next_page` (boolean, required)
- `filters` (array, optional)
- `redirect` (string | null, optional): The page the site sends this search to instead of results, when it does.

## FAQ

### What does "Search Cape Union Mart products" do?

Search capeunionmart.co.za (South Africa) by free-text query, with the site's sort orders and the filters of its Filter panel, one page at a time. Returns query, page, total, has_next_page, url, currency (ZAR), redirect, the available filters (each value as group:value, to pass back in filters) and items: id (the product id that get-product takes), style_id, url, name, brand, color, colors, price, list_price (the struck-through price when reduced), coupon (what the shopper must do to pay less than price, in the card's words, e.g. BUY 2 SAVE R200; null when the card shows none), badges (every label of the card, e.g. New In, Save The Buck), images, and the fields availability, rating, review_count, condition, shipping_price, delivery and ships_to, which are null because the result cards do not show them. The site delivers in South Africa only and has no place picker, so the script takes no zipCode or country.

### How do I automatically search Cape Union Mart products on capeunionmart.co.za?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/search-products

### Is there a capeunionmart.co.za API to search Cape Union Mart products?

You do not need one. "Search Cape Union Mart products" drives the real capeunionmart.co.za pages in a browser, so it works whether or not capeunionmart.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, total, filters, currency, redirect, has_next_page.

### Do I need to be logged in to capeunionmart.co.za?

No. It only uses pages of capeunionmart.co.za that are reachable without signing in.

### Does it change anything on capeunionmart.co.za, or only read data?

It only reads. It looks things up on capeunionmart.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/capeunionmart.co.za/search-products
