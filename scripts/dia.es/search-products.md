# Search Día Spain products

Automatically search Día Spain products on dia.es. Search the online supermarket of Día in Spain (dia.es) by free-text query, one page of 30 results at a time, with the site's sort orders (featured, price, price per unit) and filters (brand, product type, lactose free, gluten free, Día's own brand and the others the search offers). Optional: a Spanish postcode, as assortment and stock depend on it; ships_to then names it. Returns the total count, has_next_page, the filters with the values to pass back, and for each product its id, URL, name, brand, price in euros, price per kilo, litre or unit, earlier price and discount when it is reduced, picture, promotions (for example "2ª UD 50% DTO."), badges, category and whether it is in stock. A price with club_price true is for members of Día's free loyalty club. Cards show no rating and no delivery line: Get Día Spain product gives the delivery. A search with no match returns an empty list. A postcode that Día does not deliver to fails with cause "place_not_served". Texts are in Spanish.

- Site: dia.es
- Address: `reduck/dia.es/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dia.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dia.es/search-products
```

## Input

- `query` (string, required): Free-text search query, 2 to 100 characters.
- `page` (integer, optional): Result page, 30 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: rating,desc (Destacados, the default), price,asc (Precio) or price_unit,asc (Precio/Kg). The site lists fewer results when it sorts by price.
- `filters` (array, optional): Filters of the search, each as group:value, taken from filters of an earlier call for the same query, for example "brand_description:Asturiana" or "lactose_free:SI". Values of one group are alternatives; different groups all apply.
- `zipCode` (string, optional): Spanish postcode to deliver to, for example 08001. Without it, the store's default assortment (Madrid).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Día Spain products" do?

Search the online supermarket of Día in Spain (dia.es) by free-text query, one page of 30 results at a time, with the site's sort orders (featured, price, price per unit) and filters (brand, product type, lactose free, gluten free, Día's own brand and the others the search offers). Optional: a Spanish postcode, as assortment and stock depend on it; ships_to then names it. Returns the total count, has_next_page, the filters with the values to pass back, and for each product its id, URL, name, brand, price in euros, price per kilo, litre or unit, earlier price and discount when it is reduced, picture, promotions (for example "2ª UD 50% DTO."), badges, category and whether it is in stock. A price with club_price true is for members of Día's free loyalty club. Cards show no rating and no delivery line: Get Día Spain product gives the delivery. A search with no match returns an empty list. A postcode that Día does not deliver to fails with cause "place_not_served". Texts are in Spanish.

### How do I automatically search Día Spain products on dia.es?

Ask an AI agent connected to Reduck to run reduck/dia.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/search-products

### Is there a dia.es API to search Día Spain products?

You do not need one. "Search Día Spain products" drives the real dia.es pages in a browser, so it works whether or not dia.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to dia.es?

No. It only uses pages of dia.es that are reachable without signing in.

### Does it change anything on dia.es, or only read data?

It only reads. It looks things up on dia.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dia.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dia.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dia.es/search-products
