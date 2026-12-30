# Search BAUHAUS Germany products

Automatically search BAUHAUS Germany products on bauhaus.info. Search bauhaus.info, the German DIY and garden store, by free text or product number, with the site's sort orders, a price range and its filters (brand, category, product type, availability, offers, seller, rating, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its product number, link, name, subtitle, price and struck-through price in euros with the word before it (Statt or UVP), the unit the price is for, picture, rating, review count, badges, quantity discount label and stock lines. For goods sold by the pack, such as floors and tiles, price is that of the pack and unit_price that of the square metre. Stock is given online and for one BAUHAUS store, which ships_to names: the closest to zipCode (a German postcode), else the one the shop picks for the visitor. Set include_filters to get the filters of the search and the values refinements takes. The cards show no condition and no delivery line: get-product gives the delivery cost and time. A search that matches nothing returns an empty list. Texts are in German.

- Site: bauhaus.info
- Address: `reduck/bauhaus.info/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.info/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/search-products
```

## Input

- `query` (string, required): Free-text search, or a product number.
- `page` (integer, optional): Result page, 36 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the site's default), price-asc, price-desc or topseller.
- `limit` (integer, optional): Maximum number of products to return from the page.
- `zipCode` (string, optional): A German postcode: the BAUHAUS store closest to it is chosen, and its stock is given for each product.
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
- `ships_to` (string | null, required): The BAUHAUS store the page names, for example "BAUHAUS Frankfurt". Null when none is chosen.
- `page_count` (integer, required)
- `result_url` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): Only with include_filters.

## FAQ

### What does "Search BAUHAUS Germany products" do?

Search bauhaus.info, the German DIY and garden store, by free text or product number, with the site's sort orders, a price range and its filters (brand, category, product type, availability, offers, seller, rating, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its product number, link, name, subtitle, price and struck-through price in euros with the word before it (Statt or UVP), the unit the price is for, picture, rating, review count, badges, quantity discount label and stock lines. For goods sold by the pack, such as floors and tiles, price is that of the pack and unit_price that of the square metre. Stock is given online and for one BAUHAUS store, which ships_to names: the closest to zipCode (a German postcode), else the one the shop picks for the visitor. Set include_filters to get the filters of the search and the values refinements takes. The cards show no condition and no delivery line: get-product gives the delivery cost and time. A search that matches nothing returns an empty list. Texts are in German.

### How do I automatically search BAUHAUS Germany products on bauhaus.info?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/search-products

### Is there a bauhaus.info API to search BAUHAUS Germany products?

You do not need one. "Search BAUHAUS Germany products" drives the real bauhaus.info pages in a browser, so it works whether or not bauhaus.info offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, price_max, price_min, refinements, include_filters.

### What does it return?

It returns page, items, query, total, filters, currency, ships_to, page_count, result_url, has_next_page.

### Do I need to be logged in to bauhaus.info?

No. It only uses pages of bauhaus.info that are reachable without signing in.

### Does it change anything on bauhaus.info, or only read data?

It only reads. It looks things up on bauhaus.info and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.info/search-products
