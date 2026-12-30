# Search Amazon.sg products

Automatically search Amazon.sg products on amazon.sg. Search Amazon.sg by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, availability, condition, delivery, shipping_price, ships_to, images, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it (for example "Black Friday Deal"), and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice or a sustainability label. Prices are in the currency the store displays, returned as currency: Singapore dollars unless the browser prefers another. Pinned to a Singapore postcode unless zipCode gives another. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it. Many items come from the Amazon Global Store: their delivery line and shipping_price are those of a delivery from abroad.

- Site: amazon.sg
- Address: `reduck/amazon.sg/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.sg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.sg/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevanceblender (featured, the default), price-asc-rank, price-desc-rank, review-rank (average customer review), date-desc-rank (newest arrivals), exact-aware-popularity-rank (best sellers).
- `zipCode` (string, optional): Singapore postcode used to pin the store location (prices, availability).
- `price_max` (number, optional): Maximum price, in Singapore dollars: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in Singapore dollars: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, e.g. "electronics".
- `refinements` (array, optional): Filters from Amazon's left column, each as group:value (the store's own ids). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `zip` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (Singapore dollars (SGD)) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.sg products" do?

Search Amazon.sg by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, availability, condition, delivery, shipping_price, ships_to, images, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it (for example "Black Friday Deal"), and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice or a sustainability label. Prices are in the currency the store displays, returned as currency: Singapore dollars unless the browser prefers another. Pinned to a Singapore postcode unless zipCode gives another. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it. Many items come from the Amazon Global Store: their delivery line and shipping_price are those of a delivery from abroad.

### How do I automatically search Amazon.sg products on amazon.sg?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/search-products

### Is there a amazon.sg API to search Amazon.sg products?

You do not need one. "Search Amazon.sg products" drives the real amazon.sg pages in a browser, so it works whether or not amazon.sg offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.sg?

No. It only uses pages of amazon.sg that are reachable without signing in.

### Does it change anything on amazon.sg, or only read data?

It only reads. It looks things up on amazon.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.sg/search-products
