# Search Home Depot México products

Automatically search Home Depot México products on homedepot.com.mx. Search homedepot.com.mx by free-text query, 28 products a page, prices in MXN for the site's default store. Each product has its SKU, name, brand, URL, pictures, price and the price before a discount when the site gives one, rating, review count, and the pickup and delivery lines of its result card. A query that the site sends to a category page returns that page's products. A query with no match returns an empty list. has_next_page is false on the last page.

- Site: homedepot.com.mx
- Address: `reduck/homedepot.com.mx/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/search-products
```

## Input

- `query` (string, required): Free-text search query, in Spanish as shoppers type it (taladro, pintura).
- `page` (integer, optional): Result page, 28 products a page. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Home Depot México products" do?

Search homedepot.com.mx by free-text query, 28 products a page, prices in MXN for the site's default store. Each product has its SKU, name, brand, URL, pictures, price and the price before a discount when the site gives one, rating, review count, and the pickup and delivery lines of its result card. A query that the site sends to a category page returns that page's products. A query with no match returns an empty list. has_next_page is false on the last page.

### How do I automatically search Home Depot México products on homedepot.com.mx?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/search-products

### Is there a homedepot.com.mx API to search Home Depot México products?

You do not need one. "Search Home Depot México products" drives the real homedepot.com.mx pages in a browser, so it works whether or not homedepot.com.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to homedepot.com.mx?

No. It only uses pages of homedepot.com.mx that are reachable without signing in.

### Does it change anything on homedepot.com.mx, or only read data?

It only reads. It looks things up on homedepot.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com.mx/search-products
