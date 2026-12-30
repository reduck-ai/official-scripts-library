# Search Amazon.sa products

Automatically search Amazon.sa products on amazon.sa. Search Amazon.sa (Saudi Arabia) by free-text query, with Amazon's own filters: department, sort order, price range and the refinements of its left column (brand, customer reviews, delivery, the product's attributes). Returns one page of results: query, page, zip, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats). delivery is the card's first delivery line as Amazon writes it, with its condition; shipping_price is what that line adds to the price: 0 when free with no condition, null under a condition (a first order) or with no price. Prices are in the currency the store displays, returned as currency: Saudi riyal (SAR) unless the browser prefers another. Amazon.sa delivers by city and takes no postcode and no country from a signed-out visitor; ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

- Site: amazon.sa
- Address: `reduck/amazon.sa/search-products`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.sa/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.sa/search-products
```

## Input

- `query` (string, required): Free-text search query, in English or Arabic, for example air fryer.
- `page` (integer, optional): Result page, from 1 (Amazon stops near page 20). has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevanceblender (featured, the default), price-asc-rank, price-desc-rank, review-rank (average customer review), date-desc-rank (newest arrivals), exact-aware-popularity-rank (best sellers).
- `price_max` (number, optional): Maximum price, in Saudi riyal.
- `price_min` (number, optional): Minimum price, in Saudi riyal.
- `department` (string, optional): Department to search in, as its search alias (the i= parameter of an Amazon.sa results URL), for example electronics. Default: all departments.
- `refinements` (array, optional): Filters from Amazon's left column, each as group:value, as in the rh= parameter of an Amazon.sa results URL (for example p_72:4- for four stars and up). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `zip` (string, required): Empty: amazon.sa has no postcode, it delivers by city, and the store keeps the location Amazon sets for the browser.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included. When nothing matches the query, Amazon can still show a few sponsored products that are not about it.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (Saudi riyal, SAR) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.sa products" do?

Search Amazon.sa (Saudi Arabia) by free-text query, with Amazon's own filters: department, sort order, price range and the refinements of its left column (brand, customer reviews, delivery, the product's attributes). Returns one page of results: query, page, zip, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats). delivery is the card's first delivery line as Amazon writes it, with its condition; shipping_price is what that line adds to the price: 0 when free with no condition, null under a condition (a first order) or with no price. Prices are in the currency the store displays, returned as currency: Saudi riyal (SAR) unless the browser prefers another. Amazon.sa delivers by city and takes no postcode and no country from a signed-out visitor; ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.sa products on amazon.sa?

Ask an AI agent connected to Reduck to run reduck/amazon.sa/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sa/search-products

### Is there a amazon.sa API to search Amazon.sa products?

You do not need one. "Search Amazon.sa products" drives the real amazon.sa pages in a browser, so it works whether or not amazon.sa offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.sa?

No. It only uses pages of amazon.sa that are reachable without signing in.

### Does it change anything on amazon.sa, or only read data?

It only reads. It looks things up on amazon.sa and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.sa/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sa/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.sa/search-products
