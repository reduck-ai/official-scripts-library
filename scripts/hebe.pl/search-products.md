# Search Hebe.pl products

Automatically search Hebe.pl products on hebe.pl. Searches the Hebe.pl drugstore (Poland) for a phrase and returns one page of products (21 per page) with price in PLN, price before discount, 30-day lowest price, rating, review count, seller and picture, plus the total count. Returns an empty list when Hebe says nothing matched. Page through with `page`.

- Site: hebe.pl
- Address: `reduck/hebe.pl/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hebe.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hebe.pl/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): Page of results, 21 products each.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `total` (integer | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "Search Hebe.pl products" do?

Searches the Hebe.pl drugstore (Poland) for a phrase and returns one page of products (21 per page) with price in PLN, price before discount, 30-day lowest price, rating, review count, seller and picture, plus the total count. Returns an empty list when Hebe says nothing matched. Page through with `page`.

### How do I automatically search Hebe.pl products on hebe.pl?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/search-products

### Is there a hebe.pl API to search Hebe.pl products?

You do not need one. "Search Hebe.pl products" drives the real hebe.pl pages in a browser, so it works whether or not hebe.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total, currency.

### Do I need to be logged in to hebe.pl?

No. It only uses pages of hebe.pl that are reachable without signing in.

### Does it change anything on hebe.pl, or only read data?

It only reads. It looks things up on hebe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hebe.pl/search-products
