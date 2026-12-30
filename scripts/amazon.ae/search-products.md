# Search Amazon.ae products

Automatically search Amazon.ae products on amazon.ae. Search Amazon.ae (United Arab Emirates) by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results: query, page, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, delivery, shipping_price, ships_to, condition, sponsored, coupon, deal, badges, formats). deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice. Prices are in the currency the store displays, returned as currency: UAE dirhams unless the browser prefers another. Delivery lines are for the store's default location (Dubai) unless country sets a delivery to another country that Amazon's "Deliver to" list offers (BH, KW, OM, QA, SA). ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

- Site: amazon.ae
- Address: `reduck/amazon.ae/search-products`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.ae/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.ae/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevanceblender (featured, the default), price-asc-rank, price-desc-rank, review-rank (average customer review), date-desc-rank (newest arrivals), exact-aware-popularity-rank (best sellers).
- `country` (string, optional): A country code for delivery outside the UAE, from the countries Amazon's "Deliver to" picker lists (BH, KW, OM, QA, SA).
- `price_max` (number, optional): Maximum price, in UAE dirhams: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in UAE dirhams: the store's own currency, even when the page displays another.
- `department` (string, optional): Department to search in, as its search alias, as in Amazon's i= URL parameter (for example "electronics"). Default: all departments.
- `refinements` (array, optional): Filters from Amazon's left column, each as group:value, as in Amazon's rh= URL parameter. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `zip` (string, required): Empty: amazon.ae has no postcode, it delivers by city, and the store keeps its default location (Dubai). Empty when country sets a delivery abroad.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included. When nothing matches the query, Amazon can still show a few sponsored products that are not about it.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (UAE dirham, AED) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.ae products" do?

Search Amazon.ae (United Arab Emirates) by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results: query, page, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, delivery, shipping_price, ships_to, condition, sponsored, coupon, deal, badges, formats). deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice. Prices are in the currency the store displays, returned as currency: UAE dirhams unless the browser prefers another. Delivery lines are for the store's default location (Dubai) unless country sets a delivery to another country that Amazon's "Deliver to" list offers (BH, KW, OM, QA, SA). ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.ae products on amazon.ae?

Ask an AI agent connected to Reduck to run reduck/amazon.ae/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ae/search-products

### Is there a amazon.ae API to search Amazon.ae products?

You do not need one. "Search Amazon.ae products" drives the real amazon.ae pages in a browser, so it works whether or not amazon.ae offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.ae?

No. It only uses pages of amazon.ae that are reachable without signing in.

### Does it change anything on amazon.ae, or only read data?

It only reads. It looks things up on amazon.ae and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.ae/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.ae/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.ae/search-products
