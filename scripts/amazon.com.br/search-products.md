# Search Amazon.com.br products

Automatically search Amazon.com.br products on amazon.com.br. Search Amazon Brazil and get one page of products with price, rating, deals and badges.

- Site: amazon.com.br
- Address: `reduck/amazon.com.br/search-products`
- Updated: 2026-12-28 (v11)
- Author: Reduck AI (reduck)

## About

Use it to compare products on amazon.com.br. You can filter by department, price range and Amazon's other filters, and choose the sort order. You get each product's title, link, price and list price, rating, review count, image, deal and badges such as Amazon's Choice. Prices are in Brazilian reais unless the browser prefers another currency. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `zipCode` (string, optional): Brazilian postcode used to pin the store location (prices, availability).
- `price_max` (number, optional): Maximum price, in Brazilian reais: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in Brazilian reais: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, as in Amazon's i= URL parameter.
- `refinements` (array, optional): Filters as group:value, as in Amazon's rh= URL parameter.

## Output

- `url` (string, required)
- `zip` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (Brazilian reais (BRL)) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.com.br products" do?

Search Amazon.com.br by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, pix_price, pix_price_label, rating, review_count, images, sponsored, coupon, deal, badges, formats, availability, condition, delivery, shipping_price, ships_to) with currency and has_next_page. delivery is the card's first delivery line as Amazon writes it, with its condition; shipping_price is what that line adds to the price: 0 when free with no condition, null under a condition (a first order) or with no price. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice. Prices are in the currency the store displays, returned as currency: Brazilian reais unless the browser prefers another. Pinned to a Brazilian postcode. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it. pix_price is the price of a payment by Pix, with its words in pix_price_label. A card can show only that price too.

### How do I automatically search Amazon.com.br products on amazon.com.br?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/search-products

### Is there a amazon.com.br API to search Amazon.com.br products?

You do not need one. "Search Amazon.com.br products" drives the real amazon.com.br pages in a browser, so it works whether or not amazon.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.com.br?

No. It only uses pages of amazon.com.br that are reachable without signing in.

### Does it change anything on amazon.com.br, or only read data?

It only reads. It looks things up on amazon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com.br/search-products
