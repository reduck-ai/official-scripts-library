# Search Amazon.nl products

Automatically search Amazon.nl products on amazon.nl. Get Amazon Netherlands products that match a search, with price, rating and deals.

- Site: amazon.nl
- Address: `reduck/amazon.nl/search-products`
- Updated: 2026-12-29 (v12)
- Author: Reduck AI (reduck)

## About

Use it to find and compare products on amazon.nl, with Amazon's filters for department, sort order and price. You get one page of results with title, link, price, rating, deals and badges, and if there is a next page. Prices are usually in euros. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.nl/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `country` (string, optional): A country code for delivery outside the Netherlands. Amazon.nl's "Deliver to" picker lists Belgium (BE) only.
- `price_max` (number, optional): Maximum price, in euros: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in euros: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, as in Amazon's i= URL parameter.
- `refinements` (array, optional): Filters as group:value, as in Amazon's rh= URL parameter.

## Output

- `url` (string, required)
- `zip` (string, required): Empty: amazon.nl takes no postcode from a signed-out visitor.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (euros (EUR)) unless the browser prefers another, which Amazon then shows instead.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.nl products" do?

Search Amazon.nl by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, availability, condition, delivery, shipping_price, ships_to, images, sponsored, coupon, deal, badges, formats) with currency and has_next_page. delivery is the card's first delivery line, with its condition; shipping_price is what that line adds to price, 0 when free with no condition, null under a condition such as a first order. deal is the deal the card shows: its id, its label as Amazon writes it, and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice. Prices are in the currency the store displays, returned as currency: euros unless the browser prefers another. Amazon.nl takes no postcode from a signed-out visitor, so zip is empty: country BE sets a delivery to Belgium, the only other country its "Deliver to" list offers; without it, the delivery location is the one Amazon infers from the browser. ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.nl products on amazon.nl?

Ask an AI agent connected to Reduck to run reduck/amazon.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.nl/search-products

### Is there a amazon.nl API to search Amazon.nl products?

You do not need one. "Search Amazon.nl products" drives the real amazon.nl pages in a browser, so it works whether or not amazon.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.nl?

No. It only uses pages of amazon.nl that are reachable without signing in.

### Does it change anything on amazon.nl, or only read data?

It only reads. It looks things up on amazon.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.nl/search-products
