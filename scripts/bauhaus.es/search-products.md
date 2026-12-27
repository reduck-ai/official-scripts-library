# Search BAUHAUS Spain products

Automatically search BAUHAUS Spain products on bauhaus.es. Search bauhaus.es, the Spanish DIY and garden store, by free-text query, with the site's sort orders, a price range and its filters (brand, category, product type, availability, promotions, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its product number, link, name, subtitle, price and struck-through price in euros, the unit the price is for, picture, rating, review count, badges and stock lines. For goods sold by the pack, such as floors and tiles, price is that of the pack and unit_price that of the square metre. Pass zipCode (a Spanish postcode) to add the stock of the BAUHAUS store closest to it, which ships_to names; without it ships_to is null. Set include_filters to get the filters of the search and the values refinements takes. The cards show no condition and no delivery line: get-product gives the delivery cost and time. A search that matches nothing returns an empty list. Texts are in Spanish.

- Site: bauhaus.es
- Address: `reduck/bauhaus.es/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/search-products
```

## Input

- `query` (string, required): Free-text search, or a product number.
- `page` (integer, optional): Result page, 36 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the site's default), price-asc, price-desc or topseller.
- `limit` (integer, optional): Maximum number of products to return from the page.
- `zipCode` (string, optional): A Spanish postcode: the BAUHAUS store closest to it is chosen, and its stock is given for each product.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.
- `refinements` (array, optional): Filters of the site as id:value, for example brand:Bosch or availability:ONLINE. Get them from filters (include_filters) for the same query. Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the site counts for the search.
- `currency` (string, required)
- `ships_to` (string | null, required): The BAUHAUS store the page names, for example "BAUHAUS Madrid-Plenilunio". Null when none is chosen: online delivery is then the same for all of mainland Spain and the Balearic Islands.
- `page_count` (integer, required)
- `result_url` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): Only with include_filters.

## FAQ

### What does "Search BAUHAUS Spain products" do?

Search bauhaus.es, the Spanish DIY and garden store, by free-text query, with the site's sort orders, a price range and its filters (brand, category, product type, availability, promotions, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its product number, link, name, subtitle, price and struck-through price in euros, the unit the price is for, picture, rating, review count, badges and stock lines. For goods sold by the pack, such as floors and tiles, price is that of the pack and unit_price that of the square metre. Pass zipCode (a Spanish postcode) to add the stock of the BAUHAUS store closest to it, which ships_to names; without it ships_to is null. Set include_filters to get the filters of the search and the values refinements takes. The cards show no condition and no delivery line: get-product gives the delivery cost and time. A search that matches nothing returns an empty list. Texts are in Spanish.

### How do I automatically search BAUHAUS Spain products on bauhaus.es?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/search-products

### Is there a bauhaus.es API to search BAUHAUS Spain products?

You do not need one. "Search BAUHAUS Spain products" drives the real bauhaus.es pages in a browser, so it works whether or not bauhaus.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, price_max, price_min, refinements, include_filters.

### What does it return?

It returns page, items, query, total, filters, currency, ships_to, page_count, result_url, has_next_page.

### Do I need to be logged in to bauhaus.es?

No. It only uses pages of bauhaus.es that are reachable without signing in.

### Does it change anything on bauhaus.es, or only read data?

It only reads. It looks things up on bauhaus.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.es/search-products
