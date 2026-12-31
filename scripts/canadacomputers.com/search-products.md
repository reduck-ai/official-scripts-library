# Search Canada Computers products

Automatically search Canada Computers products on canadacomputers.com. Search canadacomputers.com by free-text query, with the store's sort orders and its filters (brand, current offers such as On Sale or Open Box, availability by store, customer reviews and product attributes), whose ids and values each result returns in filters, and optionally a Canadian postal code to deliver to (the store delivers in Canada only). Returns one page of 12 results: total_results, has_next_page, currency (CAD) and items, each with its id, item code, url, name, price, list price when the card shows a discount, what lowers the price (a member deal or a coupon), rating, review count, picture, online and in-store availability, free shipping, and the postal code delivered to. An empty items list means the store found nothing for the query; a postal code the store does not know fails with cause unknown_place.

- Site: canadacomputers.com
- Address: `reduck/canadacomputers.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadacomputers.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 12 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: product.position.asc (Best Match, the default), product.sales.desc (Best Selling), product.grade.desc (Best Rating), product.price.asc (Lowest Price), product.price.desc (Highest Price), product.reviews.desc (Most Reviews).
- `filters` (array, optional): Filters as facet:value, one value per facet, from filters of an earlier search, e.g. "brand_uFilter:ASUS" or "currentOffers_uFilter:On Sale".
- `zipCode` (string, optional): A Canadian postal code to deliver to (A1A 1A1), set as the site's place picker does. The store delivers in Canada only.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required)
- `currency` (string, required): CAD: the store's prices are in Canadian dollars.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Canada Computers products" do?

Search canadacomputers.com by free-text query, with the store's sort orders and its filters (brand, current offers such as On Sale or Open Box, availability by store, customer reviews and product attributes), whose ids and values each result returns in filters, and optionally a Canadian postal code to deliver to (the store delivers in Canada only). Returns one page of 12 results: total_results, has_next_page, currency (CAD) and items, each with its id, item code, url, name, price, list price when the card shows a discount, what lowers the price (a member deal or a coupon), rating, review count, picture, online and in-store availability, free shipping, and the postal code delivered to. An empty items list means the store found nothing for the query; a postal code the store does not know fails with cause unknown_place.

### How do I automatically search Canada Computers products on canadacomputers.com?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/search-products

### Is there a canadacomputers.com API to search Canada Computers products?

You do not need one. "Search Canada Computers products" drives the real canadacomputers.com pages in a browser, so it works whether or not canadacomputers.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, has_next_page, total_results.

### Do I need to be logged in to canadacomputers.com?

No. It only uses pages of canadacomputers.com that are reachable without signing in.

### Does it change anything on canadacomputers.com, or only read data?

It only reads. It looks things up on canadacomputers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadacomputers.com/search-products
