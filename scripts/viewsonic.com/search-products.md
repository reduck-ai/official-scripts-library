# Search ViewSonic US products

Automatically search ViewSonic US products on viewsonic.com. Search the products of the ViewSonic US store (viewsonic.com/us) by free-text query, with the store's sort (relevance, name, price, ascending or descending), its layered filters (pass group:value pairs from filters, for example cat:123) and its pages (24 a page). Returns the products of one page in items (name, URL, product id, picture, price and price before discount when shown, availability: stock, Add to Cart, or Contact Sales when the price is hidden), the filters the page offers with their values, total and has_next_page. A query with no product returns an empty list.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional)
- `sort` (string, optional)
- `filters` (array, optional): Layered filters as group:value, taken from filters of an earlier call (for example cat:123).
- `direction` (string, optional): Sort direction. Omit for the store's default.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `filters` (array, optional)
- `currency` (string, optional)

## FAQ

### What does "Search ViewSonic US products" do?

Search the products of the ViewSonic US store (viewsonic.com/us) by free-text query, with the store's sort (relevance, name, price, ascending or descending), its layered filters (pass group:value pairs from filters, for example cat:123) and its pages (24 a page). Returns the products of one page in items (name, URL, product id, picture, price and price before discount when shown, availability: stock, Add to Cart, or Contact Sales when the price is hidden), the filters the page offers with their values, total and has_next_page. A query with no product returns an empty list.

### How do I automatically search ViewSonic US products on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/search-products

### Is there a viewsonic.com API to search ViewSonic US products?

You do not need one. "Search ViewSonic US products" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, direction.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It only reads. It looks things up on viewsonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/search-products
