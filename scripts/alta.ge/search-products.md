# Search Alta products

Automatically search Alta products on alta.ge. Search alta.ge (Alta, an electronics shop in Georgia) by free text, in Georgian or English, with the site's sort, price range, categories, promotions and brands, 20 results a page. Returns the query, page, url, total_results, has_next_page, currency (GEL), items and the refinements this search offers, whose values go back in refinements. Each item has id, url, name, brand, sku (the shop's code), category, price and list_price (the struck price before the discount, null when there is none), monthly_installment, images, badges (such as Pre-order or eSIM), gifts, and only_in_store, true when the item is sold in Alta's stores and not online. A card shows no stock or delivery line, and the shop shows no ratings, coupons or delivery place: availability, delivery, shipping_price, ships_to, coupon, rating, review_count and condition are null. Get Alta product gives the stock line and the stores that have the item. An empty items list means the shop found nothing, or a page past the last one.

- Site: alta.ge
- Address: `reduck/alta.ge/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alta.ge/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alta.ge/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: price_up (cheapest first), price_down (dearest first), az, za (by name) or last_added (newest first). Omit for the site's default order.
- `maxPrice` (number, optional): Maximum price, in GEL.
- `minPrice` (number, optional): Minimum price, in GEL.
- `refinements` (array, optional): Filters as group:id, taken from refinements of an earlier call: category:16, promotion:1 (discounted products), brand:987. Values of one group are combined as the site does.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `refinements` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Alta products" do?

Search alta.ge (Alta, an electronics shop in Georgia) by free text, in Georgian or English, with the site's sort, price range, categories, promotions and brands, 20 results a page. Returns the query, page, url, total_results, has_next_page, currency (GEL), items and the refinements this search offers, whose values go back in refinements. Each item has id, url, name, brand, sku (the shop's code), category, price and list_price (the struck price before the discount, null when there is none), monthly_installment, images, badges (such as Pre-order or eSIM), gifts, and only_in_store, true when the item is sold in Alta's stores and not online. A card shows no stock or delivery line, and the shop shows no ratings, coupons or delivery place: availability, delivery, shipping_price, ships_to, coupon, rating, review_count and condition are null. Get Alta product gives the stock line and the stores that have the item. An empty items list means the shop found nothing, or a page past the last one.

### How do I automatically search Alta products on alta.ge?

Ask an AI agent connected to Reduck to run reduck/alta.ge/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/search-products

### Is there a alta.ge API to search Alta products?

You do not need one. "Search Alta products" drives the real alta.ge pages in a browser, so it works whether or not alta.ge offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, maxPrice, minPrice, refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to alta.ge?

No. It only uses pages of alta.ge that are reachable without signing in.

### Does it change anything on alta.ge, or only read data?

It only reads. It looks things up on alta.ge and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alta.ge/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alta.ge/search-products
