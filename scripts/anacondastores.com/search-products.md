# Search Anaconda products

Automatically search Anaconda products on anacondastores.com. Search Anaconda (anacondastores.com, Australian camping, outdoor and sports shop) by free text, with the shop's own sort orders and filters (category, brand, size, colour, price band, ratings, deal type and more). Returns one page of up to 18 products in page order: id, name, url, price, coupon, list_price (the full price before a sale), club_price (the price for members of the Adventure Club), rating, review_count, badges, promotion and picture, with the total, has_next_page and the refinements this search offers. price is what a shopper who is not a member pays for one. coupon is what to do to pay less, in the card's words: the club price and multi-buys, for example "CLUB $59; BUY 2 FOR $99"; it is null when the card shows none, and a free gift is only in promotion. When a card shows a price range across sizes, price is its low end and price_max its high end. Search cards show no stock and no delivery line, so availability, delivery and shipping_price are null: Get Anaconda product gives them. zipCode picks the store nearest to an Australian postcode, which ships_to then names; the list and its prices are the same in every store. A search with no match, and a page past the last one, return an empty list.

- Site: anacondastores.com
- Address: `reduck/anacondastores.com/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anacondastores.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "tent".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance, price-low-ano (low to high), price-high-ano (high to low), most-popular, top-rated, latest.
- `zipCode` (string, optional): An Australian postcode, for example 4000. It picks the nearest Anaconda store as the shopper's store.
- `refinements` (array, optional): Filters of the search page, each as group:value, taken from the value of an option in refinements of an earlier call, for example "brand:oztrail", "category:tents", "dealType:OnSale", "sale_price_range:[50 TO 99.99]".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price in this result.
- `refinements` (array, required): The filters this search offers.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Anaconda products" do?

Search Anaconda (anacondastores.com, Australian camping, outdoor and sports shop) by free text, with the shop's own sort orders and filters (category, brand, size, colour, price band, ratings, deal type and more). Returns one page of up to 18 products in page order: id, name, url, price, coupon, list_price (the full price before a sale), club_price (the price for members of the Adventure Club), rating, review_count, badges, promotion and picture, with the total, has_next_page and the refinements this search offers. price is what a shopper who is not a member pays for one. coupon is what to do to pay less, in the card's words: the club price and multi-buys, for example "CLUB $59; BUY 2 FOR $99"; it is null when the card shows none, and a free gift is only in promotion. When a card shows a price range across sizes, price is its low end and price_max its high end. Search cards show no stock and no delivery line, so availability, delivery and shipping_price are null: Get Anaconda product gives them. zipCode picks the store nearest to an Australian postcode, which ships_to then names; the list and its prices are the same in every store. A search with no match, and a page past the last one, return an empty list.

### How do I automatically search Anaconda products on anacondastores.com?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/search-products

### Is there a anacondastores.com API to search Anaconda products?

You do not need one. "Search Anaconda products" drives the real anacondastores.com pages in a browser, so it works whether or not anacondastores.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode, refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to anacondastores.com?

No. It only uses pages of anacondastores.com that are reachable without signing in.

### Does it change anything on anacondastores.com, or only read data?

It only reads. It looks things up on anacondastores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anacondastores.com/search-products
