# Search Corsair products

Automatically search Corsair products on corsair.com. Search Corsair's own shop (corsair.com) by free text: keyboards, mice, headsets, memory, cases, power supplies, coolers, gaming PCs and chairs. Returns one page of results in items, each with its SKU, link, name, price, struck-through price, currency, picture, badges and stock status, plus the total count and the filters the site offers for that search. Optional: sort order, in-stock only, reduced products only, a category, and filters by the id that an earlier call returned. country sets the store, with its language, currency and prices; the default is Germany. Corsair takes no postcode. A product that Corsair lists without selling it in the store has a null price and sold_in_store false. Cards show no delivery line, so availability, delivery and shipping_price are null: Get Corsair product gives them. Corsair's pages show no rating. A search with no match returns an empty list.

- Site: corsair.com
- Address: `reduck/corsair.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/corsair.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/corsair.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order. With price:ASC, products the store does not sell come first.
- `limit` (integer, optional): Products per page.
- `country` (string, optional): The country to deliver to, as a two-letter code (DE, FR, GB, US, CH, SE, JP). It sets the store, its language, currency and prices. An EU country with no store of its own (NL, AT, BE) gets the Europe store. Default DE.
- `filters` (array, optional): Filters by their id, taken from filters of an earlier call with the same query.
- `category` (string, optional): A category to search in, by the id of the site's links, for example keyboards, gaming-mouse or mousepads.
- `in_stock_only` (boolean, optional): The site's Show In Stock Only filter.
- `special_price_only` (boolean, optional): The site's Special Price filter: reduced products only.

## Output

- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `page` (integer, optional)
- `filters` (array, optional): The filters the site offers for this search.
- `total_count` (integer, optional)
- `total_pages` (integer, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Corsair products" do?

Search Corsair's own shop (corsair.com) by free text: keyboards, mice, headsets, memory, cases, power supplies, coolers, gaming PCs and chairs. Returns one page of results in items, each with its SKU, link, name, price, struck-through price, currency, picture, badges and stock status, plus the total count and the filters the site offers for that search. Optional: sort order, in-stock only, reduced products only, a category, and filters by the id that an earlier call returned. country sets the store, with its language, currency and prices; the default is Germany. Corsair takes no postcode. A product that Corsair lists without selling it in the store has a null price and sold_in_store false. Cards show no delivery line, so availability, delivery and shipping_price are null: Get Corsair product gives them. Corsair's pages show no rating. A search with no match returns an empty list.

### How do I automatically search Corsair products on corsair.com?

Ask an AI agent connected to Reduck to run reduck/corsair.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/search-products

### Is there a corsair.com API to search Corsair products?

You do not need one. "Search Corsair products" drives the real corsair.com pages in a browser, so it works whether or not corsair.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, category, in_stock_only, special_price_only.

### What does it return?

It returns url, page, items, query, filters, total_count, total_pages, has_next_page.

### Do I need to be logged in to corsair.com?

No. It only uses pages of corsair.com that are reachable without signing in.

### Does it change anything on corsair.com, or only read data?

It only reads. It looks things up on corsair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/corsair.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/corsair.com/search-products
