# Search Amazon.co.za products

Automatically search Amazon.co.za products on amazon.co.za. Search Amazon.co.za (South Africa) by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. Prices are in the currency the store displays, returned as currency: South African rand unless the browser prefers another. Amazon.co.za takes no postcode and no country from a signed-out visitor, so zip is empty and delivery is for the location Amazon infers from the browser; ships_to is that place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

- Site: amazon.co.za
- Address: `reduck/amazon.co.za/search-products`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `price_max` (number, optional): Maximum price, in South African rand: the store's own currency.
- `price_min` (number, optional): Minimum price, in South African rand: the store's own currency.
- `department` (string, optional): Department search alias, as in Amazon's i= URL parameter.
- `refinements` (array, optional): Filters as group:value, as in Amazon's rh= URL parameter.

## Output

- `url` (string, required)
- `zip` (string, required): Empty: amazon.co.za takes no postcode from a signed-out visitor.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price in this result, as the store displays it: South African rand (ZAR) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results. False on the last page, past it, and when nothing matches.

## FAQ

### What does "Search Amazon.co.za products" do?

Search Amazon.co.za (South Africa) by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, images, availability, condition, delivery, shipping_price, ships_to, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. Prices are in the currency the store displays, returned as currency: South African rand unless the browser prefers another. Amazon.co.za takes no postcode and no country from a signed-out visitor, so zip is empty and delivery is for the location Amazon infers from the browser; ships_to is that place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.co.za products on amazon.co.za?

Ask an AI agent connected to Reduck to run reduck/amazon.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/search-products

### Is there a amazon.co.za API to search Amazon.co.za products?

You do not need one. "Search Amazon.co.za products" drives the real amazon.co.za pages in a browser, so it works whether or not amazon.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.co.za?

No. It only uses pages of amazon.co.za that are reachable without signing in.

### Does it change anything on amazon.co.za, or only read data?

It only reads. It looks things up on amazon.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.za/search-products
