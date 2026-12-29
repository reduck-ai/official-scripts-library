# Search Amazon.co.jp products

Automatically search Amazon.co.jp products on amazon.co.jp. Search Amazon.co.jp and get one page of products with prices, ratings and deals.

- Site: amazon.co.jp
- Address: `reduck/amazon.co.jp/search-products`
- Updated: 2026-12-28 (v11)
- Author: Reduck AI (reduck)

## About

Use it to compare products on the Japanese Amazon store, with Amazon's own filters: department, sort order, price range and refinements. For each product you get its id, title, link, price, list price, rating, review count, image, deal and badges such as Amazon's Choice. Prices are in yen unless the browser prefers another currency. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.jp/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `country` (string, optional): A country code (US) for delivery outside Japan, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional): Japanese postcode used to pin the store location (prices, availability).
- `price_max` (number, optional): Maximum price, in Japanese yen: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in Japanese yen: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, as in Amazon's i= URL parameter.
- `refinements` (array, optional): Filters as group:value, as in Amazon's rh= URL parameter.

## Output

- `url` (string, required)
- `zip` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (Japanese yen (JPY)) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.co.jp products" do?

Search Amazon.co.jp by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, availability, condition, delivery, shipping_price, ships_to, images, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice. Prices are in the currency the store displays, returned as currency: Japanese yen unless the browser prefers another. Pinned to a Japanese postcode unless zipCode gives another; country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.co.jp products on amazon.co.jp?

Ask an AI agent connected to Reduck to run reduck/amazon.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/search-products

### Is there a amazon.co.jp API to search Amazon.co.jp products?

You do not need one. "Search Amazon.co.jp products" drives the real amazon.co.jp pages in a browser, so it works whether or not amazon.co.jp offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, zipCode, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.co.jp?

No. It only uses pages of amazon.co.jp that are reachable without signing in.

### Does it change anything on amazon.co.jp, or only read data?

It only reads. It looks things up on amazon.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.jp/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.jp/search-products
