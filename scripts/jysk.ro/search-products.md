# Search JYSK Romania products

Automatically search JYSK Romania products on jysk.ro. Search jysk.ro by free text, 36 results a page in the site's order, with the total count JYSK gives: each product's id, name, URL, price and price before the discount in lei, discount percent, offer dates, labels, rating, pictures, brand, series and the stock lines its card shows (delivery and stores). Pass zipCode (a Romanian postcode, six digits) to read the store line of the JYSK store nearest to it, which ships_to names; without it, ships_to is null and the store line counts the stores that have the product. Prices and home delivery are the same in the whole country. A postcode the site's store picker does not know fails with a not_found error. An empty list when JYSK finds nothing.

- Site: jysk.ro
- Address: `reduck/jysk.ro/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jysk.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jysk.ro/search-products
```

## Input

- `query` (string, required): Free-text search query, in Romanian (for example perna).
- `page` (integer, optional): Result page, 36 results a page. has_next_page says when to stop.
- `zipCode` (string, optional): A Romanian postcode, six digits (for example 400001). The store lines are then those of the JYSK store nearest to it, as the site's store picker finds it. Prices and home delivery are the same in the whole country.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search JYSK Romania products" do?

Search jysk.ro by free text, 36 results a page in the site's order, with the total count JYSK gives: each product's id, name, URL, price and price before the discount in lei, discount percent, offer dates, labels, rating, pictures, brand, series and the stock lines its card shows (delivery and stores). Pass zipCode (a Romanian postcode, six digits) to read the store line of the JYSK store nearest to it, which ships_to names; without it, ships_to is null and the store line counts the stores that have the product. Prices and home delivery are the same in the whole country. A postcode the site's store picker does not know fails with a not_found error. An empty list when JYSK finds nothing.

### How do I automatically search JYSK Romania products on jysk.ro?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/search-products

### Is there a jysk.ro API to search JYSK Romania products?

You do not need one. "Search JYSK Romania products" drives the real jysk.ro pages in a browser, so it works whether or not jysk.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, zipCode.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to jysk.ro?

No. It only uses pages of jysk.ro that are reachable without signing in.

### Does it change anything on jysk.ro, or only read data?

It only reads. It looks things up on jysk.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jysk.ro/search-products
