# Search Foot Locker France products

Automatically search Foot Locker France products on footlocker.fr. Searches Foot Locker France (www.footlocker.fr), one page of up to 48 products at a time, with the sort and the filters of the site (gender, brand, size, model, product type, style, age range, colour, price range, rating, discount): pass values from filters of an earlier call. For each product its id, name, link, picture, colour, price in EUR, price before a discount and the lowest price of the last 30 days, rating, review count and badges. Returns the total, the page count, the sorts and the filters with their values and counts. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page; it is null on the last page. The site answers a query with no exact match with close products.

- Site: footlocker.fr
- Address: `reduck/footlocker.fr/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/search-products
```

## Input

- `query` (string, required): The words to search, for example air force 1.
- `sort` (string, optional): The sort of the site: relevance (Résultats initiaux), name-asc, rating-desc, newArrivals, price-asc, price-desc, brand-asc.
- `limit` (integer, optional): How many products of the page to return.
- `cursor` (string, optional): next_cursor of an earlier call with the same query, sort and filters.
- `filters` (array, optional): Filter values to apply together.

## Output

- `page` (integer, required): The page read, from 0.
- `items` (array, required)
- `query` (string, required): The words the site searched.
- `sorts` (array, required)
- `total` (integer, required): How many products the search finds, all pages together.
- `filters` (array, required): The filters of the search, with their values.
- `page_count` (integer, required)
- `next_cursor` (string | null, required): Pass it as cursor for the next page. Null on the last page.

## FAQ

### What does "Search Foot Locker France products" do?

Searches Foot Locker France (www.footlocker.fr), one page of up to 48 products at a time, with the sort and the filters of the site (gender, brand, size, model, product type, style, age range, colour, price range, rating, discount): pass values from filters of an earlier call. For each product its id, name, link, picture, colour, price in EUR, price before a discount and the lowest price of the last 30 days, rating, review count and badges. Returns the total, the page count, the sorts and the filters with their values and counts. Pass next_cursor back as cursor, with the same query, sort and filters, for the next page; it is null on the last page. The site answers a query with no exact match with close products.

### How do I automatically search Foot Locker France products on footlocker.fr?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/search-products

### Is there a footlocker.fr API to search Foot Locker France products?

You do not need one. "Search Foot Locker France products" drives the real footlocker.fr pages in a browser, so it works whether or not footlocker.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, cursor, filters.

### What does it return?

It returns page, items, query, sorts, total, filters, page_count, next_cursor.

### Do I need to be logged in to footlocker.fr?

No. It only uses pages of footlocker.fr that are reachable without signing in.

### Does it change anything on footlocker.fr, or only read data?

It only reads. It looks things up on footlocker.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.fr/search-products
