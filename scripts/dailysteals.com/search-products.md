# Search Daily Steals products

Automatically search Daily Steals products on dailysteals.com. Search the products of Daily Steals (dailysteals.com), a US deals shop, by free-text query. Returns one page of 15 products: each one's id, title, URL, image, sale price (a range when its options differ in price), MSRP, discount in percent, the badge of its card and if it has options. Optional: a sort, a price range, and filters (brand, condition, category, price) taken from refinements of an earlier call with the same query. Also returns the total number of results and the filters available for this search. Pass page + 1 while has_next_page is true. The site matches loosely: a query with no close match still returns related products.

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 15 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order the site offers: featured, newest, bestselling, alphaasc (A to Z), alphadesc (Z to A), priceasc, pricedesc, avgcustomerreview. Omit for the site's default (best selling).
- `price_max` (number, optional): Maximum sale price, in US dollars (products below this price).
- `price_min` (number, optional): Minimum sale price, in US dollars.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call with the same query: brands:<name>, conditions:New, categories:<path>, price:20-50. Values of one group are combined as the page does. One price range at most.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required): True when a later page has more products.
- `refinements` (array, optional): The filters the site offers for this search, with the number of products of each option.
- `total_results` (integer | null, optional): Number of products the site gives for this search and these filters.

## FAQ

### What does "Search Daily Steals products" do?

Search the products of Daily Steals (dailysteals.com), a US deals shop, by free-text query. Returns one page of 15 products: each one's id, title, URL, image, sale price (a range when its options differ in price), MSRP, discount in percent, the badge of its card and if it has options. Optional: a sort, a price range, and filters (brand, condition, category, price) taken from refinements of an earlier call with the same query. Also returns the total number of results and the filters available for this search. Pass page + 1 while has_next_page is true. The site matches loosely: a query with no close match still returns related products.

### How do I automatically search Daily Steals products on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/search-products

### Is there a dailysteals.com API to search Daily Steals products?

You do not need one. "Search Daily Steals products" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It only reads. It looks things up on dailysteals.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/search-products
