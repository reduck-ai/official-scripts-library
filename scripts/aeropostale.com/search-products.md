# Search Aéropostale products

Automatically search Aéropostale products on aeropostale.com. Search Aéropostale (aeropostale.com, US clothing store) by free text, with the site's sort orders and its filters (gender, size, color, category). Returns one page of results with the total count, the filters the search offers with their values, and for each product its id, link (it keeps the color of the card, and Get Aéropostale product takes it), name, color, price in US dollars, the price before a discount, the promotion on the card, badges, pictures, rating and review count. coupon is a promotion that the price does not include, such as "Buy 1, Get 1 Free Jeans". list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives the words of the card. A product can come back in several colors. zipCode chooses the Aéropostale store nearest to a US ZIP code, as the site's store picker does, and ships_to names it; prices are the same for the whole country. Cards show no stock or delivery line: get-product gives both. A search with no match returns an empty list. A search that the site answers with a page of another kind, such as gift cards, fails with an error that gives that page's link.

- Site: aeropostale.com
- Address: `reduck/aeropostale.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aeropostale.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/search-products
```

## Input

- `query` (string, required): Free-text search query, or a style number.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders. Default: the site's own order for a search.
- `limit` (integer, optional): Products per page. The site shows 36.
- `filters` (array, optional): Filters as group:value, from filters of an earlier answer for the same query, e.g. "color:Black", "size:medium", "bfxGender:female". Values of one group are alternatives; different groups all apply.
- `zipCode` (string, optional): A US ZIP code: chooses the Aéropostale store nearest to it, within 300 miles.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The store chosen for zipCode, as the site names it. Null without zipCode, or when no store is within 300 miles.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Aéropostale products" do?

Search Aéropostale (aeropostale.com, US clothing store) by free text, with the site's sort orders and its filters (gender, size, color, category). Returns one page of results with the total count, the filters the search offers with their values, and for each product its id, link (it keeps the color of the card, and Get Aéropostale product takes it), name, color, price in US dollars, the price before a discount, the promotion on the card, badges, pictures, rating and review count. coupon is a promotion that the price does not include, such as "Buy 1, Get 1 Free Jeans". list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives the words of the card. A product can come back in several colors. zipCode chooses the Aéropostale store nearest to a US ZIP code, as the site's store picker does, and ships_to names it; prices are the same for the whole country. Cards show no stock or delivery line: get-product gives both. A search with no match returns an empty list. A search that the site answers with a page of another kind, such as gift cards, fails with an error that gives that page's link.

### How do I automatically search Aéropostale products on aeropostale.com?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/search-products

### Is there a aeropostale.com API to search Aéropostale products?

You do not need one. "Search Aéropostale products" drives the real aeropostale.com pages in a browser, so it works whether or not aeropostale.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, ships_to, has_next_page, total_results.

### Do I need to be logged in to aeropostale.com?

No. It only uses pages of aeropostale.com that are reachable without signing in.

### Does it change anything on aeropostale.com, or only read data?

It only reads. It looks things up on aeropostale.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aeropostale.com/search-products
