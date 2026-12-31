# Search Adorama products

Automatically search Adorama products on adorama.com. Search Adorama.com by free-text query, one page of 24 results at a time, optionally narrowed by one of the filters Adorama offers for the search (brand, price range, condition, discount and the product's attributes), whose values this script returns in filters. For each result: Adorama SKU, title, link, image, price, price before the reduction and the savings in dollars and percent, the badge the card shows, brand, category, rating, review count, stock status, whether it is used, its conditions and how many variants it has. Also gives the total number of results and has_next_page; pass page for the next page. Results come in Adorama's default order (relevancy).

- Site: adorama.com
- Address: `reduck/adorama.com/search-products`
- Updated: 2026-12-30 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `filter` (string, optional): One filter of the search, by its value from filters of an earlier call for the same query, e.g. Brand_Sony or Item-Condition_Used-Items.
- `country` (string, optional): Country code to deliver to, e.g. CA. Default US.
- `zipCode` (string, optional): ZIP or postal code to deliver to, as Adorama's delivery picker takes it, e.g. 10001. Without it, the place the site picks.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required): The page returned.
- `items` (array, required): The results in page order.
- `query` (string, required): The query searched.
- `filters` (array, required): The filters Adorama offers for this search, with their values.
- `has_next_page` (boolean, required): True when Adorama offers a next page.
- `total` (integer | null, optional): Number of results Adorama states for the search and filter.
- `currency` (string, optional): Currency of the prices (USD).

## FAQ

### What does "Search Adorama products" do?

Search Adorama.com by free-text query, one page of 24 results at a time, optionally narrowed by one of the filters Adorama offers for the search (brand, price range, condition, discount and the product's attributes), whose values this script returns in filters. For each result: Adorama SKU, title, link, image, price, price before the reduction and the savings in dollars and percent, the badge the card shows, brand, category, rating, review count, stock status, whether it is used, its conditions and how many variants it has. Also gives the total number of results and has_next_page; pass page for the next page. Results come in Adorama's default order (relevancy).

### How do I automatically search Adorama products on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/search-products

### Is there a adorama.com API to search Adorama products?

You do not need one. "Search Adorama products" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, filter, country, zipCode.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It only reads. It looks things up on adorama.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/search-products
