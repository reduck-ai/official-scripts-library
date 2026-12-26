# Search Foot Locker products

Automatically search Foot Locker products on footlocker.com. Searches Foot Locker US (www.footlocker.com), one page of up to 48 products at a time, with the sort and the filters of the site (gender, kids age range, brand, size, category, price, color, style, sport, rating and more): pass values from filters of an earlier call. For each product its id, name, link, picture, color, price and price before a discount in USD, rating, review count and badges. Returns the total, the page count, the sorts and the filters with their values and counts. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page; it is null on the last page. A result card shows no delivery: get-product gives it, for a zip code.

- Site: footlocker.com
- Address: `reduck/footlocker.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.com/search-products
```

## Input

- `query` (string, required): The words to search, for example air force 1.
- `sort` (string, optional): The sort of the site: relevance (Featured), price-asc, price-desc, newArrivals, rating-desc, name-asc, brand-asc.
- `limit` (integer, optional): How many products of the page to return.
- `cursor` (string, optional): next_cursor of an earlier call with the same query, sort and filters.
- `filters` (array, optional): Filter values to apply together.
- `zipCode` (string, optional): A US zip code to ship to (Puerto Rico's too, for example 00901), as the site's zip picker takes it. The result cards show no delivery, so it changes no field.

## Output

- `page` (integer, required): The page read, from 0.
- `items` (array, required)
- `query` (string, required): The words the site searched.
- `sorts` (array, required)
- `total` (integer, required): How many products the search finds, all pages together.
- `filters` (array, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `next_cursor` (string | null, required): Pass it as cursor for the next page. Null on the last page.

## FAQ

### What does "Search Foot Locker products" do?

Searches Foot Locker US (www.footlocker.com), one page of up to 48 products at a time, with the sort and the filters of the site (gender, kids age range, brand, size, category, price, color, style, sport, rating and more): pass values from filters of an earlier call. For each product its id, name, link, picture, color, price and price before a discount in USD, rating, review count and badges. Returns the total, the page count, the sorts and the filters with their values and counts. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page; it is null on the last page. A result card shows no delivery: get-product gives it, for a zip code.

### How do I automatically search Foot Locker products on footlocker.com?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/search-products

### Is there a footlocker.com API to search Foot Locker products?

You do not need one. "Search Foot Locker products" drives the real footlocker.com pages in a browser, so it works whether or not footlocker.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor, filters, zipCode.

### What does it return?

It returns page, items, query, sorts, total, filters, currency, page_count, next_cursor.

### Do I need to be logged in to footlocker.com?

No. It only uses pages of footlocker.com that are reachable without signing in.

### Does it change anything on footlocker.com, or only read data?

It only reads. It looks things up on footlocker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.com/search-products
