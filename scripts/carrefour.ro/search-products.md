# Search Carrefour Romania products

Automatically search Carrefour Romania products on carrefour.ro. Search Carrefour.ro (Romania), the online shop of Carrefour's supermarkets and non-food, by free-text query, with the site's sorts, a price range and its filters (category, brand, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id (Get Carrefour Romania product takes it), product code, link, name, price in lei (RON) with the struck-through price, the price for holders of the Act for Good loyalty card, the coupon or code that lowers the price with its condition and dates, discount label, badges, picture, rating and review count. A coupon that the purchase earns for a later one is only in badges. Search cards show no stock or delivery line: Get Carrefour Romania product gives them. Prices are the same for the whole country. A search with no match, or a page past the last one, returns an empty list. Texts are in Romanian.

- Site: carrefour.ro
- Address: `reduck/carrefour.ro/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): A page holds 24 products, or 48 when limit is above 24.
- `sort` (string, optional)
- `limit` (integer, optional)
- `filters` (array, optional): Values of the site's filters, each as given in filters of an earlier search, for example brand=Lavazza or cat=10671. Several values of one filter widen it; one cat only.
- `max_price` (number, optional)
- `min_price` (number, optional)

## Output

- `items` (array, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Carrefour Romania products" do?

Search Carrefour.ro (Romania), the online shop of Carrefour's supermarkets and non-food, by free-text query, with the site's sorts, a price range and its filters (category, brand, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id (Get Carrefour Romania product takes it), product code, link, name, price in lei (RON) with the struck-through price, the price for holders of the Act for Good loyalty card, the coupon or code that lowers the price with its condition and dates, discount label, badges, picture, rating and review count. A coupon that the purchase earns for a later one is only in badges. Search cards show no stock or delivery line: Get Carrefour Romania product gives them. Prices are the same for the whole country. A search with no match, or a page past the last one, returns an empty list. Texts are in Romanian.

### How do I automatically search Carrefour Romania products on carrefour.ro?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/search-products

### Is there a carrefour.ro API to search Carrefour Romania products?

You do not need one. "Search Carrefour Romania products" drives the real carrefour.ro pages in a browser, so it works whether or not carrefour.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, max_price, min_price.

### What does it return?

It returns url, items, filters, currency, has_next_page, total_results.

### Do I need to be logged in to carrefour.ro?

No. It only uses pages of carrefour.ro that are reachable without signing in.

### Does it change anything on carrefour.ro, or only read data?

It only reads. It looks things up on carrefour.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.ro/search-products
