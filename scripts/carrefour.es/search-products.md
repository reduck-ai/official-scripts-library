# Search Carrefour Spain products

Automatically search Carrefour Spain products on carrefour.es. Search Carrefour.es (supermarket and non-food) by free-text query, 24 results a page, with the price sorts and the site's filters (category, brand, price band, sold by Carrefour, size, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id, barcode, link, name, brand, price in euros with the struck-through price, unit price, picture, the card's delivery and pickup lines, whether it is in stock, badges (for example 3x2, Envío gratis), seller, whether it is online only, and the price of other sellers' offers. Search cards show no rating. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). A search with no match returns an empty list. When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

- Site: carrefour.es
- Address: `reduck/carrefour.es/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.es/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "leche" or "televisor samsung".
- `page` (integer, optional): Results page of 24, from 1.
- `sort` (string, optional): Price from low to high or from high to low. Omit for relevance.
- `filters` (array, optional): Filters as the site gives them in filters[].values[].filter, e.g. "brand:samsung", "sold_by_c4:true", "price:1.0-2.0". Get them from a first search.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of each item's price: EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `url` (string, optional)
- `filters` (array, optional): Empty when the search went to a category page.
- `redirect_url` (string | null, optional): The category page the site sent the search to (a brand or a category name), whose products items lists. Null for a plain search.

## FAQ

### What does "Search Carrefour Spain products" do?

Search Carrefour.es (supermarket and non-food) by free-text query, 24 results a page, with the price sorts and the site's filters (category, brand, price band, sold by Carrefour, size, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id, barcode, link, name, brand, price in euros with the struck-through price, unit price, picture, the card's delivery and pickup lines, whether it is in stock, badges (for example 3x2, Envío gratis), seller, whether it is online only, and the price of other sellers' offers. Search cards show no rating. Prices and delivery are those of Carrefour's default Madrid store (postal code 28232). A search with no match returns an empty list. When Carrefour refuses this browser, the run fails with cause "blocked". Texts are in Spanish.

### How do I automatically search Carrefour Spain products on carrefour.es?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/search-products

### Is there a carrefour.es API to search Carrefour Spain products?

You do not need one. "Search Carrefour Spain products" drives the real carrefour.es pages in a browser, so it works whether or not carrefour.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, filters, currency, redirect_url, has_next_page, total_results.

### Do I need to be logged in to carrefour.es?

No. It only uses pages of carrefour.es that are reachable without signing in.

### Does it change anything on carrefour.es, or only read data?

It only reads. It looks things up on carrefour.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.es/search-products
