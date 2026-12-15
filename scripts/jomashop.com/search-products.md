# Search Jomashop products

Automatically search Jomashop products on jomashop.com. Search Jomashop (watches, handbags, sunglasses, fragrances, jewelry and more) by free-text query, with the site's sort orders. Returns one page of results (60 by default) in items, each with its URL, SKU, brand, name, price, the asking price before the coupon, the retail price, the discount label (for example "35% Off"), the coupon amount and code when the card shows one, condition, in-stock flag and picture. price is the price the card shows in bold: the price after coupon when the item has a coupon, else the asking price. Prices are in US dollars. total_results is the count the site gives. Jomashop's search is semantic: a query that matches nothing still returns the closest products.

- Site: jomashop.com
- Address: `reduck/jomashop.com/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jomashop.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jomashop.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 1-based.
- `sort` (string, optional): Sort order of the site: popularity (default), price-asc (Price: Low to High), price-desc (Price High to Low).
- `limit` (integer, optional): Results per page (the site shows 60).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: USD.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Jomashop products" do?

Search Jomashop (watches, handbags, sunglasses, fragrances, jewelry and more) by free-text query, with the site's sort orders. Returns one page of results (60 by default) in items, each with its URL, SKU, brand, name, price, the asking price before the coupon, the retail price, the discount label (for example "35% Off"), the coupon amount and code when the card shows one, condition, in-stock flag and picture. price is the price the card shows in bold: the price after coupon when the item has a coupon, else the asking price. Prices are in US dollars. total_results is the count the site gives. Jomashop's search is semantic: a query that matches nothing still returns the closest products.

### How do I automatically search Jomashop products on jomashop.com?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/search-products

### Is there a jomashop.com API to search Jomashop products?

You do not need one. "Search Jomashop products" drives the real jomashop.com pages in a browser, so it works whether or not jomashop.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to jomashop.com?

No. It only uses pages of jomashop.com that are reachable without signing in.

### Does it change anything on jomashop.com, or only read data?

It only reads. It looks things up on jomashop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jomashop.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jomashop.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jomashop.com/search-products
