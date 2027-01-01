# Search Aroma-Zone products

Automatically search Aroma-Zone products on aroma-zone.com. Search the French natural beauty and essential oils shop Aroma-Zone (aroma-zone.com) by free text, with the shop's own sort orders and filters: price range, and refinements such as category, skin type, hair type or beauty concern. Returns one page of 24 products with total_results, has_next_page and the refinements this search offers, each with its values and counts. Each item has its name, link and product_id (Get Aroma-Zone product takes both), price and struck-through list_price, unit price, size shown, number of sizes, picture, rating, review count, stock and badges. The price is the one of the size the card shows. country sets the delivery country, as the shop's country picker does: prices and stock depend on it, and it takes no postcode. coupon gives the promo code offer that the page shows, never taken off the price. A card shows no delivery line: Get Aroma-Zone product gives it. items is empty when nothing matches, and past the last page. Texts are in French.

- Site: aroma-zone.com
- Address: `reduck/aroma-zone.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aroma-zone.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/search-products
```

## Input

- `query` (string, required): Free-text search query, in French.
- `page` (integer, optional): Result page, 24 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: price_asc, price_desc, name_asc, name_desc, createdAt_desc (newest), createdAt_asc (oldest), best_sellers. Omit for the shop's default, relevance.
- `country` (string, optional): The delivery country, as a two-letter code of the shop's country picker (FR, BE, CH, GB). Prices and stock depend on it; GB prices are in pounds.
- `price_max` (integer, optional): Maximum price, in the store's currency. The shop's price filter goes from 0 to 100.
- `price_min` (integer, optional): Minimum price, in the store's currency. The shop's price filter goes from 0 to 100.
- `refinements` (array, optional): Filters as id:value, taken from refinements of an earlier call with the same query, for example "categories:Huiles essentielles". Values of one filter are alternatives; different filters all apply. A filter the shop does not offer is refused.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required): The filters this search offers.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `country` (string, optional)

## FAQ

### What does "Search Aroma-Zone products" do?

Search the French natural beauty and essential oils shop Aroma-Zone (aroma-zone.com) by free text, with the shop's own sort orders and filters: price range, and refinements such as category, skin type, hair type or beauty concern. Returns one page of 24 products with total_results, has_next_page and the refinements this search offers, each with its values and counts. Each item has its name, link and product_id (Get Aroma-Zone product takes both), price and struck-through list_price, unit price, size shown, number of sizes, picture, rating, review count, stock and badges. The price is the one of the size the card shows. country sets the delivery country, as the shop's country picker does: prices and stock depend on it, and it takes no postcode. coupon gives the promo code offer that the page shows, never taken off the price. A card shows no delivery line: Get Aroma-Zone product gives it. items is empty when nothing matches, and past the last page. Texts are in French.

### How do I automatically search Aroma-Zone products on aroma-zone.com?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/search-products

### Is there a aroma-zone.com API to search Aroma-Zone products?

You do not need one. "Search Aroma-Zone products" drives the real aroma-zone.com pages in a browser, so it works whether or not aroma-zone.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, country, refinements, has_next_page, total_results.

### Do I need to be logged in to aroma-zone.com?

No. It only uses pages of aroma-zone.com that are reachable without signing in.

### Does it change anything on aroma-zone.com, or only read data?

It only reads. It looks things up on aroma-zone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aroma-zone.com/search-products
