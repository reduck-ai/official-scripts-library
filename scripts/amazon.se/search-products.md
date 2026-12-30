# Search Amazon.se products

Automatically search Amazon.se products on amazon.se. Search Amazon.se by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. Prices are in the currency the store displays, returned as currency: Swedish kronor unless the browser prefers another. Pinned to a Swedish postcode unless zipCode gives another. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

- Site: amazon.se
- Address: `reduck/amazon.se/search-products`
- Updated: 2026-12-29 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.se/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `zipCode` (string, optional): Swedish postcode used to pin the store location (prices, availability).
- `price_max` (number, optional): Maximum price, in Swedish kronor: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in Swedish kronor: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, as in Amazon's i= URL parameter.
- `refinements` (array, optional): Filters as group:value, as in Amazon's rh= URL parameter.

## Output

- `url` (string, required)
- `zip` (string, required): The Swedish postcode the store was pinned to for this search.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: Swedish kronor (SEK) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.se products" do?

Search Amazon.se by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. Prices are in the currency the store displays, returned as currency: Swedish kronor unless the browser prefers another. Pinned to a Swedish postcode unless zipCode gives another. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.se products on amazon.se?

Ask an AI agent connected to Reduck to run reduck/amazon.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.se/search-products

### Is there a amazon.se API to search Amazon.se products?

You do not need one. "Search Amazon.se products" drives the real amazon.se pages in a browser, so it works whether or not amazon.se offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.se?

No. It only uses pages of amazon.se that are reachable without signing in.

### Does it change anything on amazon.se, or only read data?

It only reads. It looks things up on amazon.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.se/search-products
