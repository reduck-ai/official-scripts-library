# Search Bob Shop products

Automatically search Bob Shop products on bobshop.co.za. Search Bob Shop (bobshop.co.za), the South African marketplace, by free-text query, with the site's own sort, price range, category and filters (brand, condition, sale format, delivery options, seller type and the product's attributes). Returns one page of results: url, total_results, has_next_page, the filters the site offers for this search, and items (id, url, name, price in rand, list_price, discount_label, sale_format, buy_now_price, bid_count, status, images, condition, delivery, shipping_price, seller, sponsored). Bob Shop sells at a fixed price (Buy now) and by auction: for an auction, price is the current or starting bid that the card shows, and buy_now_price is the price to buy it at once, when the seller gives one. discount_label of an auction is about its buy-now price. A card shows a delivery line only when shipping is free, so delivery and shipping_price are null otherwise; Get Bob Shop product gives them. The site shows close matches when nothing matches exactly. A page past the last one returns an empty list. Sponsored products are mixed with the results and change between runs.

- Site: bobshop.co.za
- Address: `reduck/bobshop.co.za/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bobshop.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, of 24 results plus the sponsored ones. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Default, Price (lowest price), HigherPrice (highest price), Ending (ending soon), Opening (what's new), HotCount (hot selling).
- `limit` (integer, optional): The most items to return from the page. Default: all of them.
- `filters` (array, optional): Filters as name:value, from filters of an earlier search, for example Condition:1 (new), TradeType:5 (buy now), ShippingSystem:FreeShipping or pa_Brand:Logitech. Brand and attribute filters appear only inside a category. For some searches the site keeps a few products of its choice on top of page 1, whatever the brand filter.
- `category` (string, optional): Category to search in, by its id, for example 7963 (Mice). Default: all categories.
- `price_max` (number, optional): Maximum price, in rand.
- `price_min` (number, optional): Minimum price, in rand.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `category` (object | null, required): The category the site put this search in. Null when it searched them all.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Bob Shop products" do?

Search Bob Shop (bobshop.co.za), the South African marketplace, by free-text query, with the site's own sort, price range, category and filters (brand, condition, sale format, delivery options, seller type and the product's attributes). Returns one page of results: url, total_results, has_next_page, the filters the site offers for this search, and items (id, url, name, price in rand, list_price, discount_label, sale_format, buy_now_price, bid_count, status, images, condition, delivery, shipping_price, seller, sponsored). Bob Shop sells at a fixed price (Buy now) and by auction: for an auction, price is the current or starting bid that the card shows, and buy_now_price is the price to buy it at once, when the seller gives one. discount_label of an auction is about its buy-now price. A card shows a delivery line only when shipping is free, so delivery and shipping_price are null otherwise; Get Bob Shop product gives them. The site shows close matches when nothing matches exactly. A page past the last one returns an empty list. Sponsored products are mixed with the results and change between runs.

### How do I automatically search Bob Shop products on bobshop.co.za?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/search-products

### Is there a bobshop.co.za API to search Bob Shop products?

You do not need one. "Search Bob Shop products" drives the real bobshop.co.za pages in a browser, so it works whether or not bobshop.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, category, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, category, currency, has_next_page, total_results.

### Do I need to be logged in to bobshop.co.za?

No. It only uses pages of bobshop.co.za that are reachable without signing in.

### Does it change anything on bobshop.co.za, or only read data?

It only reads. It looks things up on bobshop.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bobshop.co.za/search-products
