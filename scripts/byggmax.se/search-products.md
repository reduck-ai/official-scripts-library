# Search Byggmax Sweden products

Automatically search Byggmax Sweden products on byggmax.se. Search byggmax.se, the Swedish building materials and DIY store, by free text or article number, with the site's sort orders, a price range and its filters (brand, products on campaign, store products, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its article number, link, name, brand, price and earlier price in SEK as the card shows them, discount, last day of the offer, badges, picture, rating on 5 and review count. coupon is the offer of a card for who buys several, in its words, such as "3 för 2" or "Pallpris" (a lower price for a full pallet, which get-product gives); price is without it. For floors and other goods sold by measure, price is per price_unit (for example m2). price_label is "från" when the price starts there. zipCode picks the Byggmax store of that place, as the site does: products, prices and stock are then those of that store, which ships_to names; without it, the whole range is searched and ships_to is null. Cards show a stock line only when a product is out of stock, and no delivery line: get-product gives both. Some searches open a page of the shop instead of results: landing_url names it, and its products are returned when it lists some. Set include_filters to get the filters and the values refinements takes. The site's how-to projects are left out of items, so a page can hold fewer than 36. A search that matches nothing returns an empty list. Texts are in Swedish.

- Site: byggmax.se
- Address: `reduck/byggmax.se/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/byggmax.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/byggmax.se/search-products
```

## Input

- `query` (string, required): Free-text search, or an article number.
- `page` (integer, optional): Result page, 36 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: popular (Mest populärt), name (Namn), price-asc (Lägsta pris) or price-desc (Högsta pris).
- `limit` (integer, optional): Maximum number of products to return from the page.
- `zipCode` (string, optional): A Swedish postcode, for example 11432: the site then shows the products, prices and stock of the Byggmax store of that place.
- `price_max` (number, optional): Maximum price in SEK.
- `price_min` (number, optional): Minimum price in SEK.
- `refinements` (array, optional): Filters of the site as id:value, for example am_on_sale:1 for the products on campaign. Get them from filters (include_filters) for the same query. Values of one filter are alternatives; different filters all apply.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The Byggmax store whose range, prices and stock are shown.
- `page_count` (integer, required)
- `landing_url` (string | null, required): The page of the shop that this search opens. Null when it shows results.
- `has_next_page` (boolean, required)
- `filters` (array, optional)

## FAQ

### What does "Search Byggmax Sweden products" do?

Search byggmax.se, the Swedish building materials and DIY store, by free text or article number, with the site's sort orders, a price range and its filters (brand, products on campaign, store products, technical values), one page of 36 products at a time. Returns the total the site counts, page, page_count, has_next_page and items, each with its article number, link, name, brand, price and earlier price in SEK as the card shows them, discount, last day of the offer, badges, picture, rating on 5 and review count. coupon is the offer of a card for who buys several, in its words, such as "3 för 2" or "Pallpris" (a lower price for a full pallet, which get-product gives); price is without it. For floors and other goods sold by measure, price is per price_unit (for example m2). price_label is "från" when the price starts there. zipCode picks the Byggmax store of that place, as the site does: products, prices and stock are then those of that store, which ships_to names; without it, the whole range is searched and ships_to is null. Cards show a stock line only when a product is out of stock, and no delivery line: get-product gives both. Some searches open a page of the shop instead of results: landing_url names it, and its products are returned when it lists some. Set include_filters to get the filters and the values refinements takes. The site's how-to projects are left out of items, so a page can hold fewer than 36. A search that matches nothing returns an empty list. Texts are in Swedish.

### How do I automatically search Byggmax Sweden products on byggmax.se?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/search-products

### Is there a byggmax.se API to search Byggmax Sweden products?

You do not need one. "Search Byggmax Sweden products" drives the real byggmax.se pages in a browser, so it works whether or not byggmax.se offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, price_max, price_min, refinements, include_filters.

### What does it return?

It returns url, page, items, query, total, filters, currency, ships_to, page_count, landing_url, has_next_page.

### Do I need to be logged in to byggmax.se?

No. It only uses pages of byggmax.se that are reachable without signing in.

### Does it change anything on byggmax.se, or only read data?

It only reads. It looks things up on byggmax.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/byggmax.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/byggmax.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/byggmax.se/search-products
