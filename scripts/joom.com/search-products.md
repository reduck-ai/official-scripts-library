# Search Joom products

Automatically search Joom products on joom.com. Search joom.com by free-text query and get the first page of results as Joom shows it (about 25 products), in the store language you pick (de by default). Each item gives its id, URL, name, price, the price before a discount when shown, currency, pictures, rating and rating count, brand, the delivery dates the card shows, and whether it is an ad. Also returns the total Joom states. An empty list means Joom found nothing.

- Site: joom.com
- Address: `reduck/joom.com/search-products`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joom.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joom.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `language` (string, optional): Joom store language as in its URLs, e.g. de, fr, en.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (string | null, required): The result count as Joom writes it, e.g. 400.000+.
- `currency` (string | null, required)

## FAQ

### What does "Search Joom products" do?

Search joom.com by free-text query and get the first page of results as Joom shows it (about 25 products), in the store language you pick (de by default). Each item gives its id, URL, name, price, the price before a discount when shown, currency, pictures, rating and rating count, brand, the delivery dates the card shows, and whether it is an ad. Also returns the total Joom states. An empty list means Joom found nothing.

### How do I automatically search Joom products on joom.com?

Ask an AI agent connected to Reduck to run reduck/joom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/search-products

### Is there a joom.com API to search Joom products?

You do not need one. "Search Joom products" drives the real joom.com pages in a browser, so it works whether or not joom.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: language.

### What does it return?

It returns url, items, query, total, currency.

### Do I need to be logged in to joom.com?

No. It only uses pages of joom.com that are reachable without signing in.

### Does it change anything on joom.com, or only read data?

It only reads. It looks things up on joom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joom.com/search-products
