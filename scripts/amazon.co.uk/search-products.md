# Search Amazon.co.uk products

Automatically search Amazon.co.uk products on amazon.co.uk. Search Amazon.co.uk with Amazon's own filters and get one page of products with prices and ratings.

- Site: amazon.co.uk
- Address: `reduck/amazon.co.uk/search-products`
- Updated: 2026-12-29 (v17)
- Author: Reduck AI (reduck)

## About

Use it to compare products or find deals. You can filter by department, price range and refinements, and choose the sort order. For each product you get its id, title, link, price, list price, rating, reviews, image, sponsored flag, deal and badges. Prices are in pounds unless the browser prefers another currency. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `country` (string, optional): A country code (IE) for delivery outside the United Kingdom, from the countries Amazon's "Deliver to" picker lists. zipCode is then not used.
- `zipCode` (string, optional): UK postcode used to pin the store location (prices, availability).
- `price_max` (number, optional): Maximum price, in pounds sterling: the store's own currency, even when the page displays another.
- `price_min` (number, optional): Minimum price, in pounds sterling: the store's own currency, even when the page displays another.
- `department` (string, optional): Department search alias, from list_search_filters.
- `refinements` (array, optional): Filters as group:value, from list_search_filters for the same query.

## Output

- `url` (string, required)
- `zip` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the page shows it: GBP, the store's own currency, which the script sets whatever the browser's country.
- `has_next_page` (boolean, required): True when Amazon offers a next page of results for this search. False on the last page, on a page past the last one, and when nothing matches the query.

## FAQ

### What does "Search Amazon.co.uk products" do?

Search Amazon.co.uk by free-text query, with Amazon's own filters: department, sort order, price range and refinements. Returns one page of results (asin, name, url, price, list_price, member_price, member_price_label, rating, review_count, availability, condition, delivery, shipping_price, ships_to, images, sponsored, coupon, deal, badges, formats) with currency and has_next_page. deal is the deal the card shows: its id, its label as Amazon writes it (for example "Early Black Friday"), and the end of its countdown when it shows one. badges are the other badges of the card, for example Amazon's Choice or a sustainability label. Prices are in pounds (GBP), as a UK shopper sees them, whatever the country of the browser: the script sets the store's currency and a UK postcode (zipCode gives another). country sets a delivery to another country that Amazon's "Deliver to" list offers (zip is then empty). ships_to is the delivery place as the page names it. member_price is the price that only Prime members pay, with the words of the page in member_price_label. A card can show only that price: price is then equal to it.

### How do I automatically search Amazon.co.uk products on amazon.co.uk?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/search-products

### Is there a amazon.co.uk API to search Amazon.co.uk products?

You do not need one. "Search Amazon.co.uk products" drives the real amazon.co.uk pages in a browser, so it works whether or not amazon.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, zipCode, price_max, price_min, department, refinements.

### What does it return?

It returns url, zip, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.co.uk?

No. It only uses pages of amazon.co.uk that are reachable without signing in.

### Does it change anything on amazon.co.uk, or only read data?

It only reads. It looks things up on amazon.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.uk/search-products
