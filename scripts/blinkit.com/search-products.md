# Search blinkit products

Automatically search blinkit products on blinkit.com. Search blinkit.com (India) for products and get the first page of results as blinkit shows them: each product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture, stock, delivery time, and its other pack sizes. Prices and stock are those of the store that serves the pincode given, or blinkit's default area (in Gurugram) without one. Returns the total count blinkit gives for the search. An empty list means blinkit found nothing. A pincode that blinkit does not find or does not deliver to fails with a user error.

- Site: blinkit.com
- Address: `reduck/blinkit.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blinkit.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blinkit.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in blinkit's search box.
- `zipCode` (string, optional): An Indian pincode (6 digits, such as 560001) to deliver to: prices and stock are then those of the store that serves it. Omit for blinkit's default area.

## Output

- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `complete` (boolean, optional): False when blinkit has more results than this first page.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search blinkit products" do?

Search blinkit.com (India) for products and get the first page of results as blinkit shows them: each product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture, stock, delivery time, and its other pack sizes. Prices and stock are those of the store that serves the pincode given, or blinkit's default area (in Gurugram) without one. Returns the total count blinkit gives for the search. An empty list means blinkit found nothing. A pincode that blinkit does not find or does not deliver to fails with a user error.

### How do I automatically search blinkit products on blinkit.com?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/search-products

### Is there a blinkit.com API to search blinkit products?

You do not need one. "Search blinkit products" drives the real blinkit.com pages in a browser, so it works whether or not blinkit.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: zipCode.

### What does it return?

It returns items, query, complete, currency, total_results.

### Do I need to be logged in to blinkit.com?

No. It only uses pages of blinkit.com that are reachable without signing in.

### Does it change anything on blinkit.com, or only read data?

It only reads. It looks things up on blinkit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blinkit.com/search-products
