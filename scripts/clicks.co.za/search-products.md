# Search Clicks products

Automatically search Clicks products on clicks.co.za. Search Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, by free-text query, with the site's own sort orders, minimum rating and filters (category, brand, price range, promotion, skin type and other attributes). Returns one page of results: total_results, has_next_page, the filters the site offers for this search, and items (id, url, name, brand, price in rand, coupon, list_price, images, availability, delivery, rating, promotions, categories). price is the price the card shows, with a promotion already in it when it lowers the price of one item. coupon is what the shopper must do to pay less than price, in the site's words: buy several, such as 3 for 2, or have a ClubCard. list_price is the regular price of a reduced product, which the site holds in its data but does not draw on the card. promotions lists every offer, in price or not. availability and delivery are the delivery line of the card; a product that is out of stock has none, and in_stock says it. Scheduled medicines are sold in the app and in store only. A search with no match returns an empty list, and so does a page past the last one. The site shows no review count on a result: Get Clicks product gives it.

- Site: clicks.co.za
- Address: `reduck/clicks.co.za/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clicks.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site.
- `limit` (integer, optional): The most items to return from the page. Default: all of them.
- `filters` (array, optional): Filters as name:value, from filters of an earlier search, for example brandName:Dove, priceRange:R100 - R199.99, newFlag:true or categories.lvl1:Beauty > Hair. Two values of one name widen the search, two names narrow it.
- `per_page` (integer, optional): Results per page, as the site offers them.
- `rating_min` (integer, optional): Minimum average rating, out of 5.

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

### What does "Search Clicks products" do?

Search Clicks (clicks.co.za), the South African pharmacy, health and beauty retailer, by free-text query, with the site's own sort orders, minimum rating and filters (category, brand, price range, promotion, skin type and other attributes). Returns one page of results: total_results, has_next_page, the filters the site offers for this search, and items (id, url, name, brand, price in rand, coupon, list_price, images, availability, delivery, rating, promotions, categories). price is the price the card shows, with a promotion already in it when it lowers the price of one item. coupon is what the shopper must do to pay less than price, in the site's words: buy several, such as 3 for 2, or have a ClubCard. list_price is the regular price of a reduced product, which the site holds in its data but does not draw on the card. promotions lists every offer, in price or not. availability and delivery are the delivery line of the card; a product that is out of stock has none, and in_stock says it. Scheduled medicines are sold in the app and in store only. A search with no match returns an empty list, and so does a page past the last one. The site shows no review count on a result: Get Clicks product gives it.

### How do I automatically search Clicks products on clicks.co.za?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/search-products

### Is there a clicks.co.za API to search Clicks products?

You do not need one. "Search Clicks products" drives the real clicks.co.za pages in a browser, so it works whether or not clicks.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, per_page, rating_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to clicks.co.za?

No. It only uses pages of clicks.co.za that are reachable without signing in.

### Does it change anything on clicks.co.za, or only read data?

It only reads. It looks things up on clicks.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clicks.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clicks.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clicks.co.za/search-products
