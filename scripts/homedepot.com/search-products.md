# Search Home Depot products

Automatically search Home Depot products on homedepot.com. Search Home Depot (US) products, one page at a time.

- Site: homedepot.com
- Address: `reduck/homedepot.com/search-products`
- Updated: 2026-12-20 (v19)
- Author: Reduck AI (reduck)

## About

Use it to compare products or follow prices on HomeDepot.com. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "cordless drill".
- `page` (integer, optional): Result page, 24 products per page.
- `zipCode` (string, optional): A US ZIP code to deliver to, e.g. "10001". Without it, Home Depot picks one from the shopper's address.

## Output

- `page` (integer, required)
- `items` (array, required): The products of the page, 24 at most. Empty past the last page Home Depot serves.
- `query` (string, required)
- `url` (string, optional): The Home Depot page that shows these results, at this page's offset.
- `total` (integer | null, optional): The number of products Home Depot reports for the search.
- `currency` (string, optional): ISO 4217 code of the prices: USD.

## FAQ

### What does "Search Home Depot products" do?

Search HomeDepot.com (US) products by free-text query, 24 per page: name, brand, price and price before discount in USD, pictures, rating, review count, the pickup and delivery lines of each result card, ship-to-home price, delivery dates and stock. A query that Home Depot sends to a category page returns that page's products. A query that Home Depot answers with a product page, such as a product's Internet number, returns that one product, and total is null. On a browser that Home Depot serves no result page to, the pickup and delivery lines are null.

### How do I automatically search Home Depot products on homedepot.com?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/search-products

### Is there a homedepot.com API to search Home Depot products?

You do not need one. "Search Home Depot products" drives the real homedepot.com pages in a browser, so it works whether or not homedepot.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, total, currency.

### Do I need to be logged in to homedepot.com?

No. It only uses pages of homedepot.com that are reachable without signing in.

### Does it change anything on homedepot.com, or only read data?

It only reads. It looks things up on homedepot.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com/search-products
