# Search Albertsons products

Automatically search Albertsons products on albertsons.com. Search Albertsons.com by free-text query, at the store that serves a US ZIP code, one page at a time (30 results a page; sponsored ones are marked and come on top of them). Returns the total count, and for each product its id, link, name, price in US dollars, list_price (the crossed-out price before a discount), coupon (a coupon to clip, or an offer on several items), unit price, size, rating, review count, picture, badges, promotion with its end date, and ships_to, the place as the site names it. availability is "Out of stock" when the card says so, else null; the site puts these last on each page, whatever the sort. price_note is "approx" for a product sold by weight. Filters of the page's left column come back in filters: pass their values back as filters. onDeal keeps the products with a deal. A query with no match returns an empty list. A ZIP code that only sister stores (Safeway, Vons…) serve is refused, with their names. Pass an id or a url to Get Albertsons product for the details.

- Site: albertsons.com
- Address: `reduck/albertsons.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/albertsons.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/albertsons.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "coffee".
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: Best Match, Price low to high, Most Popular.
- `limit` (integer, optional): Results a page, the sponsored ones not counted. Keep the same limit from one page to the next.
- `onDeal` (boolean, optional): Tick the site's Deals box: only the products with a deal.
- `filters` (array, optional): Filters of the left column, each as the value given in filters of an earlier call for this query, e.g. "brand:Starbucks" or "departmentName:Beverages".
- `zipCode` (string, optional): US ZIP code to deliver to, e.g. "89123": prices, stock and coupons are those of the Albertsons store that serves it. Default 83713 (Boise, Idaho), the site's own.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the page offers for this query.
- `ships_to` (string, required): The place in the site's header.
- `store_id` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Albertsons products" do?

Search Albertsons.com by free-text query, at the store that serves a US ZIP code, one page at a time (30 results a page; sponsored ones are marked and come on top of them). Returns the total count, and for each product its id, link, name, price in US dollars, list_price (the crossed-out price before a discount), coupon (a coupon to clip, or an offer on several items), unit price, size, rating, review count, picture, badges, promotion with its end date, and ships_to, the place as the site names it. availability is "Out of stock" when the card says so, else null; the site puts these last on each page, whatever the sort. price_note is "approx" for a product sold by weight. Filters of the page's left column come back in filters: pass their values back as filters. onDeal keeps the products with a deal. A query with no match returns an empty list. A ZIP code that only sister stores (Safeway, Vons…) serve is refused, with their names. Pass an id or a url to Get Albertsons product for the details.

### How do I automatically search Albertsons products on albertsons.com?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/search-products

### Is there a albertsons.com API to search Albertsons products?

You do not need one. "Search Albertsons products" drives the real albertsons.com pages in a browser, so it works whether or not albertsons.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, onDeal, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, ships_to, store_id, has_next_page, total_results.

### Do I need to be logged in to albertsons.com?

No. It only uses pages of albertsons.com that are reachable without signing in.

### Does it change anything on albertsons.com, or only read data?

It only reads. It looks things up on albertsons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/albertsons.com/search-products
