# Search Carrefour Spain products

Automatically search Carrefour Spain products on carrefour.es. Search Carrefour.es (supermarket and non-food) by free-text query, 24 results a page, with the price sorts and the site's filters (category, brand, price band, sold by Carrefour, size, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id, barcode, link, name, brand, price in euros with the struck-through price, coupon (what to do to pay less, such as 3x2, with its terms), every promotion with its last day, unit price, picture, the card's delivery and pickup lines, whether it is in stock, badges (for example 3x2, Envío gratis), seller, whether it is online only, and the price of other sellers' offers. Search cards show no rating. zipCode, a Spanish postcode, sets the place to deliver to: the range, price and stock of supermarket products depend on it, and ships_to names it on each of them. Without it, the place is the site's default (28232, Madrid). Other products are the same in the whole country, and their ships_to is null. A postcode Carrefour does not know is refused. Carrefour.es delivers in Spain only. A search with no match returns an empty list. Texts are in Spanish.

- Site: carrefour.es
- Address: `reduck/carrefour.es/search-products`
- Updated: 2026-12-28 (v4)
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
- `zipCode` (string, optional): A Spanish postcode of 5 digits to deliver to, e.g. "08001". It changes the range, price and stock of supermarket products. Omit for the site's default (28232, Madrid).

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

Search Carrefour.es (supermarket and non-food) by free-text query, 24 results a page, with the price sorts and the site's filters (category, brand, price band, sold by Carrefour, size, colour). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id, barcode, link, name, brand, price in euros with the struck-through price, coupon (what to do to pay less, such as 3x2, with its terms), every promotion with its last day, unit price, picture, the card's delivery and pickup lines, whether it is in stock, badges (for example 3x2, Envío gratis), seller, whether it is online only, and the price of other sellers' offers. Search cards show no rating. zipCode, a Spanish postcode, sets the place to deliver to: the range, price and stock of supermarket products depend on it, and ships_to names it on each of them. Without it, the place is the site's default (28232, Madrid). Other products are the same in the whole country, and their ships_to is null. A postcode Carrefour does not know is refused. Carrefour.es delivers in Spain only. A search with no match returns an empty list. Texts are in Spanish.

### How do I automatically search Carrefour Spain products on carrefour.es?

Ask an AI agent connected to Reduck to run reduck/carrefour.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.es/search-products

### Is there a carrefour.es API to search Carrefour Spain products?

You do not need one. "Search Carrefour Spain products" drives the real carrefour.es pages in a browser, so it works whether or not carrefour.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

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
