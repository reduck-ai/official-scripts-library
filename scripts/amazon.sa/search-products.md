# Search Amazon.sa products

Automatically search Amazon.sa products on amazon.sa. Search Amazon.sa (Saudi Arabia) by free-text query, with Amazon's own filters: department, sort order, price range and the refinements of its left column (brand, customer reviews, delivery, the product's attributes). Returns one page of results (limit cuts it): query, page, url, currency, has_next_page and items (asin, title, url, price, list_price, rating, review_count, image_url, sponsored, deal, badges, formats). Prices are in the currency the store displays, returned as currency: Saudi riyal (SAR) unless the browser prefers another. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products.

- Site: amazon.sa
- Address: `reduck/amazon.sa/search-products`
- Updated: 2026-12-09 (v1)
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
- `limit` (integer, optional): Return at most this many results of the page, in page order. Omit for all of them.
- `price_max` (number, optional): Maximum price, in Saudi riyal.
- `price_min` (number, optional): Minimum price, in Saudi riyal.
- `department` (string, optional): Department to search in, as its search alias (the i= parameter of an Amazon.sa results URL), for example electronics. Default: all departments.
- `refinements` (array, optional): Filters from Amazon's left column, each as group:value, as in the rh= parameter of an Amazon.sa results URL (for example p_72:4- for four stars and up). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required): The results URL the run read.
- `page` (integer, required)
- `items` (array, required): The results in page order, sponsored ones included.
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price in this result, as the store displays it.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Amazon.sa products" do?

Search Amazon.sa (Saudi Arabia) by free-text query, with Amazon's own filters: department, sort order, price range and the refinements of its left column (brand, customer reviews, delivery, the product's attributes). Returns one page of results (limit cuts it): query, page, url, currency, has_next_page and items (asin, title, url, price, list_price, rating, review_count, image_url, sponsored, deal, badges, formats). Prices are in the currency the store displays, returned as currency: Saudi riyal (SAR) unless the browser prefers another. has_next_page is false on the last page, on a page past the last one and when nothing matches; then Amazon can still show a few unrelated sponsored products.

### How do I automatically search Amazon.sa products on amazon.sa?

Ask an AI agent connected to Reduck to run reduck/amazon.sa/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sa/search-products

### Is there a amazon.sa API to search Amazon.sa products?

You do not need one. "Search Amazon.sa products" drives the real amazon.sa pages in a browser, so it works whether or not amazon.sa offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, department, refinements.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to amazon.sa?

No. It only uses pages of amazon.sa that are reachable without signing in.

### Does it change anything on amazon.sa, or only read data?

It only reads. It looks things up on amazon.sa and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.sa/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sa/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.sa/search-products
