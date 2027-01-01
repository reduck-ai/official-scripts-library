# Search Beymen products

Automatically search Beymen products on beymen.com. Search beymen.com (Türkiye) by free text, with Beymen's sort orders and paging (48 products a page). Returns query, page, sort, total_count, total_pages, has_next_page, currency (TRY) and items: id, url, name, brand, price, list_price and discount when the card shows a reduction, coupon (the campaign price the card shows, for The One members, a bank card or 2 or more items, with its conditions), promotions (each campaign with its price), images, in_stock, colour, colour count, sizes with their stock, and sponsored. Beymen shows no rating, stock line or delivery line on its cards: those fields are null. A search with no match returns an empty list. Beymen delivers within Türkiye only and has no place picker.

- Site: beymen.com
- Address: `reduck/beymen.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beymen.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beymen.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "gömlek" or a brand.
- `page` (integer, optional): Result page, 48 products a page; total_pages says how many.
- `sort` (string, optional): Sort order: akillisiralama (smart, the default), yeniurunler (new arrivals), artanfiyat (price ascending), azalanfiyat (price descending), editor (editor's order), indirimliurunler (discounted first).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `total_pages` (integer, required)
- `url` (string, optional)
- `sort` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Beymen products" do?

Search beymen.com (Türkiye) by free text, with Beymen's sort orders and paging (48 products a page). Returns query, page, sort, total_count, total_pages, has_next_page, currency (TRY) and items: id, url, name, brand, price, list_price and discount when the card shows a reduction, coupon (the campaign price the card shows, for The One members, a bank card or 2 or more items, with its conditions), promotions (each campaign with its price), images, in_stock, colour, colour count, sizes with their stock, and sponsored. Beymen shows no rating, stock line or delivery line on its cards: those fields are null. A search with no match returns an empty list. Beymen delivers within Türkiye only and has no place picker.

### How do I automatically search Beymen products on beymen.com?

Ask an AI agent connected to Reduck to run reduck/beymen.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/search-products

### Is there a beymen.com API to search Beymen products?

You do not need one. "Search Beymen products" drives the real beymen.com pages in a browser, so it works whether or not beymen.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, currency, total_count, total_pages, has_next_page.

### Do I need to be logged in to beymen.com?

No. It only uses pages of beymen.com that are reachable without signing in.

### Does it change anything on beymen.com, or only read data?

It only reads. It looks things up on beymen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beymen.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beymen.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beymen.com/search-products
