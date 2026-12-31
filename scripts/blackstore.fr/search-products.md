# Search Blackstore France products

Automatically search Blackstore France products on blackstore.fr. Search Blackstore (blackstore.fr, French fashion and sneakers shop for women and men) by free text, one page of about 24 to 40 products at a time, with the shop's sorts, a price range and its filters (gender, product type, brand, sizes). Each product has its id and link (Get Blackstore France product takes either), name, brand, price in euros, the struck-through price when everyone gets a reduction, number of colours, badges and pictures. Many reductions are for members of the shop's free loyalty programme only: price is then what everyone else pays, member_price the reduced price, and coupon gives the offer in the shop's words. price_from is true when price is the lowest of several sizes. Set include_filters to get the filters of the search, and pass their ids back in filters. For a brand name, the shop opens the page of the brand: opened_listing then gives its title. A search with no match, or a page past the last one, returns an empty list with the shop's message. A search that opens a page without products, such as the help page, is refused. Cards show no stock, delivery, rating or condition: these are null, and Get Blackstore France product gives stock and delivery. The shop takes no delivery postcode or country. Texts are in French.

- Site: blackstore.fr
- Address: `reduck/blackstore.fr/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackstore.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/search-products
```

## Input

- `query` (string, required): Free-text search: words, a brand or a product type, best in French, or a product id.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: emerchScore-desc (best sellers, the shop's default), price-asc, price-desc. The shop sorts on the member price of a product that has one.
- `filters` (array, optional): Filters of the shop, by the ids that include_filters returns, for example genre:homme or marques:tommy_jeans. Values of one group are alternatives; different groups all apply.
- `price_max` (number, optional): Maximum price in euros. The shop counts the member price of a product that has one, so price can be higher.
- `price_min` (number, optional): Minimum price in euros. The shop counts the member price of a product that has one.
- `include_filters` (boolean, optional): True to return the filters that this search offers.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `message` (string | null, required): What the shop says when it has no result.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `opened_listing` (string | null, required): The title of the brand or category page that the shop opened for this search. Null for a results page.
- `filters` (array, optional)
- `price_range` (object, optional): The lowest and highest prices of the results. The shop counts the member price where there is one.

## FAQ

### What does "Search Blackstore France products" do?

Search Blackstore (blackstore.fr, French fashion and sneakers shop for women and men) by free text, one page of about 24 to 40 products at a time, with the shop's sorts, a price range and its filters (gender, product type, brand, sizes). Each product has its id and link (Get Blackstore France product takes either), name, brand, price in euros, the struck-through price when everyone gets a reduction, number of colours, badges and pictures. Many reductions are for members of the shop's free loyalty programme only: price is then what everyone else pays, member_price the reduced price, and coupon gives the offer in the shop's words. price_from is true when price is the lowest of several sizes. Set include_filters to get the filters of the search, and pass their ids back in filters. For a brand name, the shop opens the page of the brand: opened_listing then gives its title. A search with no match, or a page past the last one, returns an empty list with the shop's message. A search that opens a page without products, such as the help page, is refused. Cards show no stock, delivery, rating or condition: these are null, and Get Blackstore France product gives stock and delivery. The shop takes no delivery postcode or country. Texts are in French.

### How do I automatically search Blackstore France products on blackstore.fr?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/search-products

### Is there a blackstore.fr API to search Blackstore France products?

You do not need one. "Search Blackstore France products" drives the real blackstore.fr pages in a browser, so it works whether or not blackstore.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, filters, message, price_range, has_next_page, total_results, opened_listing.

### Do I need to be logged in to blackstore.fr?

No. It only uses pages of blackstore.fr that are reachable without signing in.

### Does it change anything on blackstore.fr, or only read data?

It only reads. It looks things up on blackstore.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackstore.fr/search-products
