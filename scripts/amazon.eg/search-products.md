# Search Amazon.eg products

Automatically search Amazon.eg products on amazon.eg. Search Amazon.eg (Egypt) by free-text query, in English or Arabic, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results: query, page, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, delivery, shipping_price, ships_to, condition, sponsored, coupon, deal, badges, formats). delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. Prices are in Egyptian pounds. Texts are in the language Amazon serves the browser, English or Arabic. Amazon.eg delivers by governorate and takes no postcode and no other country from a signed-out visitor, so zip is empty; ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

- Site: amazon.eg
- Address: `reduck/amazon.eg/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.eg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.eg/search-products
```

## Input

- `query` (string, required): Free-text search query, in English or Arabic.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevanceblender (featured, the default), price-asc-rank, price-desc-rank, review-rank (average customer review), date-desc-rank (newest arrivals), exact-aware-popularity-rank (best sellers).
- `price_max` (number, optional): Maximum price, in Egyptian pounds.
- `price_min` (number, optional): Minimum price, in Egyptian pounds.
- `department` (string, optional): Department to search in, as its search alias, as in Amazon's i= URL parameter (for example "electronics"). Default: all departments.
- `refinements` (array, optional): Filters from Amazon's left column, each as group:value, as in Amazon's rh= URL parameter. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `zip` (string, required): Empty: Amazon.eg delivers by governorate and takes no postcode.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included. When nothing matches the query, Amazon can still show a few sponsored products that are not about it.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: Egyptian pounds, EGP.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.eg products" do?

Search Amazon.eg (Egypt) by free-text query, in English or Arabic, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results: query, page, url, currency, has_next_page and items (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, delivery, shipping_price, ships_to, condition, sponsored, coupon, deal, badges, formats). delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. Prices are in Egyptian pounds. Texts are in the language Amazon serves the browser, English or Arabic. Amazon.eg delivers by governorate and takes no postcode and no other country from a signed-out visitor, so zip is empty; ships_to is the delivery place as the page names it. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.eg products on amazon.eg?

Ask an AI agent connected to Reduck to run reduck/amazon.eg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.eg/search-products

### Is there a amazon.eg API to search Amazon.eg products?

You do not need one. "Search Amazon.eg products" drives the real amazon.eg pages in a browser, so it works whether or not amazon.eg offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.eg?

No. It only uses pages of amazon.eg that are reachable without signing in.

### Does it change anything on amazon.eg, or only read data?

It only reads. It looks things up on amazon.eg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.eg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.eg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.eg/search-products
