# Search hmv.com products

Automatically search hmv.com products on hmv.com. Search hmv.com (HMV, UK: music, vinyl, CDs, films, TV, technology, books, pop culture, clothing) by free text, with its department, sort orders, page size and its "Ships To" country filter. Returns one page of 24, 48 or 72 results: URL and id (Get hmv.com product takes the URL), name, artist, format, price in pounds with the page's text, the price before the discount and the badge when a card shows a reduction, picture, and the total count. A search that names an artist can open that artist's page: the results are then that page's products. Cards show no stock line, rating or delivery: Get hmv.com product gives the delivery line. An empty list means hmv.com found nothing, or the page is after the last one.

- Site: hmv.com
- Address: `reduck/hmv.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.com/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional)
- `limit` (integer, optional)
- `country` (string, optional): The country to deliver to, as a two-letter code: hmv.com ships to GB, FR, BE, DE, NL and IE. The search then keeps the products it ships there.
- `category` (string, optional): The department of the search box. Omit for all products.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer | null, optional)
- `currency` (string | null, optional)
- `ships_to` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search hmv.com products" do?

Search hmv.com (HMV, UK: music, vinyl, CDs, films, TV, technology, books, pop culture, clothing) by free text, with its department, sort orders, page size and its "Ships To" country filter. Returns one page of 24, 48 or 72 results: URL and id (Get hmv.com product takes the URL), name, artist, format, price in pounds with the page's text, the price before the discount and the badge when a card shows a reduction, picture, and the total count. A search that names an artist can open that artist's page: the results are then that page's products. Cards show no stock line, rating or delivery: Get hmv.com product gives the delivery line. An empty list means hmv.com found nothing, or the page is after the last one.

### How do I automatically search hmv.com products on hmv.com?

Ask an AI agent connected to Reduck to run reduck/hmv.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/search-products

### Is there a hmv.com API to search hmv.com products?

You do not need one. "Search hmv.com products" drives the real hmv.com pages in a browser, so it works whether or not hmv.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, category.

### What does it return?

It returns url, page, items, total, currency, ships_to, has_next_page.

### Do I need to be logged in to hmv.com?

No. It only uses pages of hmv.com that are reachable without signing in.

### Does it change anything on hmv.com, or only read data?

It only reads. It looks things up on hmv.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.com/search-products
