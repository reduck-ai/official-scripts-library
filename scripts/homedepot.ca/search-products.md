# Search Home Depot Canada products

Automatically search Home Depot Canada products on homedepot.ca. Search homedepot.ca by free-text query, 40 products a page, with the site's sort orders, optionally for a Canadian delivery postal code. Each product has its SKU, name, brand, model number, price and the price before a discount in CAD, picture, rating, review count, its delivery and store lines as the card writes them, the postal code they ship to, promotion stripe and badges. A query that Home Depot sends to a category page (drill goes to Drills) returns that category's products, with the category in category. A query with no match returns an empty list. has_next_page is false on the last page. Home Depot delivers only in Canada.

- Site: homedepot.ca
- Address: `reduck/homedepot.ca/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 40 products a page.
- `sort` (string, optional): relevance (Recommended, the default), price-asc, price-desc, reviewAvgRating (Highest Rated).
- `zipCode` (string, optional): A Canadian postal code to deliver to, such as V6B 1A1. Without it, the postal code the site picks for this browser.

## Output

- `url` (string, required): The page the search ended on: a category page when Home Depot sends the query to one.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `category` (string | null, optional): The category path when the search was sent to a category page.

## FAQ

### What does "Search Home Depot Canada products" do?

Search homedepot.ca by free-text query, 40 products a page, with the site's sort orders, optionally for a Canadian delivery postal code. Each product has its SKU, name, brand, model number, price and the price before a discount in CAD, picture, rating, review count, its delivery and store lines as the card writes them, the postal code they ship to, promotion stripe and badges. A query that Home Depot sends to a category page (drill goes to Drills) returns that category's products, with the category in category. A query with no match returns an empty list. has_next_page is false on the last page. Home Depot delivers only in Canada.

### How do I automatically search Home Depot Canada products on homedepot.ca?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/search-products

### Is there a homedepot.ca API to search Home Depot Canada products?

You do not need one. "Search Home Depot Canada products" drives the real homedepot.ca pages in a browser, so it works whether or not homedepot.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, category, currency, has_next_page, total_results.

### Do I need to be logged in to homedepot.ca?

No. It only uses pages of homedepot.ca that are reachable without signing in.

### Does it change anything on homedepot.ca, or only read data?

It only reads. It looks things up on homedepot.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.ca/search-products
