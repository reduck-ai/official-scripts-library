# Search DICK'S products

Automatically search DICK'S products on dickssportinggoods.com. Search DICK'S Sporting Goods in the US and get one page of products with prices and ratings.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/search-products`
- Updated: 2026-12-27 (v10)
- Author: Reduck AI (reduck)

## About

Use it to compare sports gear. For each product you get its id, name, brand, link, price range in US dollars, discount, rating, review count, badge and colors, plus the filters the site offers for the search. For some category words the site sends you to a category page: then the list is empty and the answer gives that page's link. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dickssportinggoods.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (any, optional): The site's sort orders: relevance (Most Relevant), top_sellers, savings (Savings High to Low), price_low, price_high, newest (New Products), brand (Brand A-Z).
- `filters` (array, optional): Filters to apply, each as <filter id>:<value>, taken from the filters a search returns (for example "5382:Tumblers" or "X_BRAND:YETI"). Values of one filter are alternatives; different filters all apply.
- `zipCode` (string, optional): US ZIP code to ship to, as the site's delivery location takes it. The site delivers in the US only. Without it, ships_to is null.
- `page_size` (any, optional): Products per page, as the site offers.

## Output

- `page` (integer, required)
- `items` (array, required): The products of the page, in the site's order.
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search, with the count of products for each value.
- `page_size` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The site's count of products for the search and filters.
- `landing_page_url` (string | null, required): The category page the site opens instead of results for some queries (a category word such as "golf balls"). Then items is empty and landing_page_url gives that page. Null otherwise.

## FAQ

### What does "Search DICK'S products" do?

Search DICK'S Sporting Goods (US) by free-text query, with the site's sort orders, page sizes (48, 96 or 144) and its filters (brand, category, color, price band, rating and the product's own attributes). Returns one page of products in the site's order: product id, name, brand, link, price range and regular price in US dollars, discount, the coupon (what to do to pay less, such as "Buy 2 for $40") and the promotion line of the card, rating, review count, badge and colors, plus the total count, has_next_page and the filters the site offers for the search, each value with its count and the string to pass back. With a US ZIP code, each product names that delivery place as the site does ("Ship to 10001"); the site delivers in the US only. A query with one match, or a product id, returns that one product. The site sends some queries (a category word such as golf balls) to a category page: then items is empty and landing_page_url gives that page. A query with no match returns an empty list.

### How do I automatically search DICK'S products on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/search-products

### Is there a dickssportinggoods.com API to search DICK'S products?

You do not need one. "Search DICK'S products" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, page_size.

### What does it return?

It returns page, items, query, filters, page_size, has_next_page, total_results, landing_page_url.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/search-products
