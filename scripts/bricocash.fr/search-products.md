# Search Brico Cash products

Automatically search Brico Cash products on bricocash.fr. Search Brico Cash France (bricocash.fr) by free text, one page of up to 48 products at a time, in the site's order or sorted by price or rating, with the site's own filters: price range, minimum discount, brand, seller and the product's characteristics. Each product has its code, link, name, brand, price and struck-through price in euros, coupon (an offer for holders of the loyalty card), price per unit of measure, picture, stock line, home delivery and pickup lines, seller, rating, review count, badges and categories. Returns total, total_pages, has_next_page and the filters offered for this search, each value with the id to pass back in filters. Prices and stock of Brico Cash's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it; the search then lists what that store can sell. Without zipCode, the site shows recommended prices (price_is_recommended is true) and no store stock. A search with no match returns an empty list; a page past the last one and a postcode with no store fail with a not_found error. The cards show no delivery price: Get Brico Cash product gives it.

- Site: bricocash.fr
- Address: `reduck/bricocash.fr/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricocash.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/search-products
```

## Input

- `query` (string, required): Free-text search, for example "perceuse".
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Lowest price first, highest price first, or best rated first. Leave out for the site's relevance order.
- `filters` (array, optional): Filter ids from filters of a previous search, such as brand=BOSCH or Type de produit=Marteau perforateur. Values of one filter are alternatives; different filters all apply. For the discount, use min_discount.
- `zipCode` (string, optional): A postcode of France, such as 01000: gives the prices and the stock of the first store that the site's store picker lists for it. Leave out for the site as a visitor with no store sees it.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.
- `min_discount` (integer, optional): Keeps the products reduced by at least this percentage.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the site counts for this search.
- `filters` (array, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `ships_to` (string | null, optional): The store chosen for zipCode. Null when none is chosen.

## FAQ

### What does "Search Brico Cash products" do?

Search Brico Cash France (bricocash.fr) by free text, one page of up to 48 products at a time, in the site's order or sorted by price or rating, with the site's own filters: price range, minimum discount, brand, seller and the product's characteristics. Each product has its code, link, name, brand, price and struck-through price in euros, coupon (an offer for holders of the loyalty card), price per unit of measure, picture, stock line, home delivery and pickup lines, seller, rating, review count, badges and categories. Returns total, total_pages, has_next_page and the filters offered for this search, each value with the id to pass back in filters. Prices and stock of Brico Cash's own products depend on the store: zipCode, a French postcode, chooses the first store that the site's store picker lists for it, and ships_to names it; the search then lists what that store can sell. Without zipCode, the site shows recommended prices (price_is_recommended is true) and no store stock. A search with no match returns an empty list; a page past the last one and a postcode with no store fail with a not_found error. The cards show no delivery price: Get Brico Cash product gives it.

### How do I automatically search Brico Cash products on bricocash.fr?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/search-products

### Is there a bricocash.fr API to search Brico Cash products?

You do not need one. "Search Brico Cash products" drives the real bricocash.fr pages in a browser, so it works whether or not bricocash.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, price_max, price_min, min_discount.

### What does it return?

It returns page, items, query, total, filters, currency, ships_to, total_pages, has_next_page.

### Do I need to be logged in to bricocash.fr?

No. It only uses pages of bricocash.fr that are reachable without signing in.

### Does it change anything on bricocash.fr, or only read data?

It only reads. It looks things up on bricocash.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricocash.fr/search-products
