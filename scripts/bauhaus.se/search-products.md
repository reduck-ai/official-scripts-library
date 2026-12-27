# Search BAUHAUS Sweden products

Automatically search BAUHAUS Sweden products on bauhaus.se. Search bauhaus.se, the Swedish DIY and garden store, by free text or article number, with the site's sort orders, a price range and its filters (brand, category, product type, stock, campaign, technical values), one page of 35 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its article number, link, name, brand, price and ordinary price in SEK as the card shows them, badges, picture, online stock line and rating on 5. For floors, tiles and other goods sold by measure, the card shows the price per measure: price is then per price_unit (for example M2) and item_price is the price of one item. Some searches open a page of the shop instead of results (for example toalett): the products of that page are returned, and landing_url names it. Set include_filters to get the filters of the search and the values refinements takes. zipCode sets the delivery postcode, which ships_to names. Cards show no review count, condition or delivery line: get-product gives the delivery cost. A search that matches nothing returns an empty list. Texts are in Swedish.

- Site: bauhaus.se
- Address: `reduck/bauhaus.se/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/search-products
```

## Input

- `query` (string, required): Free-text search, or an article number.
- `page` (integer, optional): Result page, 35 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: relevance (Relevans), price-asc (Lägsta pris), price-desc (Högsta pris), newest (Nyheter) or campaign (Kampanj).
- `limit` (integer, optional): Maximum number of products to return from the page.
- `zipCode` (string, optional): A Swedish postcode, for example 11432, set as the delivery place.
- `price_max` (number, optional): Maximum price in SEK.
- `price_min` (number, optional): Minimum price in SEK.
- `refinements` (array, optional): Filters of the site as id:value, for example brand:DEWALT. Get them from filters (include_filters) for the same query. Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `ships_to` (string | null, required)
- `page_count` (integer, required)
- `landing_url` (string | null, required): The page of the shop that this search opens. Null when it shows results.
- `has_next_page` (boolean, required)
- `filters` (array, optional)

## FAQ

### What does "Search BAUHAUS Sweden products" do?

Search bauhaus.se, the Swedish DIY and garden store, by free text or article number, with the site's sort orders, a price range and its filters (brand, category, product type, stock, campaign, technical values), one page of 35 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its article number, link, name, brand, price and ordinary price in SEK as the card shows them, badges, picture, online stock line and rating on 5. For floors, tiles and other goods sold by measure, the card shows the price per measure: price is then per price_unit (for example M2) and item_price is the price of one item. Some searches open a page of the shop instead of results (for example toalett): the products of that page are returned, and landing_url names it. Set include_filters to get the filters of the search and the values refinements takes. zipCode sets the delivery postcode, which ships_to names. Cards show no review count, condition or delivery line: get-product gives the delivery cost. A search that matches nothing returns an empty list. Texts are in Swedish.

### How do I automatically search BAUHAUS Sweden products on bauhaus.se?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/search-products

### Is there a bauhaus.se API to search BAUHAUS Sweden products?

You do not need one. "Search BAUHAUS Sweden products" drives the real bauhaus.se pages in a browser, so it works whether or not bauhaus.se offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, price_max, price_min, refinements, include_filters.

### What does it return?

It returns url, page, items, query, total, filters, currency, ships_to, page_count, landing_url, has_next_page.

### Do I need to be logged in to bauhaus.se?

No. It only uses pages of bauhaus.se that are reachable without signing in.

### Does it change anything on bauhaus.se, or only read data?

It only reads. It looks things up on bauhaus.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.se/search-products
