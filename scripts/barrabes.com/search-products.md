# Search Barrabes products

Automatically search Barrabes products on barrabes.com. Search barrabes.com as its search box does: the products in items, each with its id and URL (for get-product), name, brand, price and price before the discount, discount, currency, picture, sizes in stock and category, plus the total count. Optional sort (relevance, price up or down), page and limit (up to 100 a page). An empty list means the site has no match. The search box gives no coupon, delivery, rating or stock line: those fields are null; get-product gives them.

- Site: barrabes.com
- Address: `reduck/barrabes.com/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barrabes.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barrabes.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): Order of the results.
- `limit` (integer, optional): Products per page.

## Output

- `items` (array, required)
- `total` (integer | null, required)
- `currency` (string | null, required)
- `page` (integer, optional)
- `query` (string, optional)
- `complete` (boolean, optional)

## FAQ

### What does "Search Barrabes products" do?

Search barrabes.com as its search box does: the products in items, each with its id and URL (for get-product), name, brand, price and price before the discount, discount, currency, picture, sizes in stock and category, plus the total count. Optional sort (relevance, price up or down), page and limit (up to 100 a page). An empty list means the site has no match. The search box gives no coupon, delivery, rating or stock line: those fields are null; get-product gives them.

### How do I automatically search Barrabes products on barrabes.com?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/search-products

### Is there a barrabes.com API to search Barrabes products?

You do not need one. "Search Barrabes products" drives the real barrabes.com pages in a browser, so it works whether or not barrabes.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns page, items, query, total, complete, currency.

### Do I need to be logged in to barrabes.com?

No. It only uses pages of barrabes.com that are reachable without signing in.

### Does it change anything on barrabes.com, or only read data?

It only reads. It looks things up on barrabes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barrabes.com/search-products
