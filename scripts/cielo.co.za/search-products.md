# Search Cielo furniture products

Automatically search Cielo furniture products on cielo.co.za. Searches cielo.co.za, the South African furniture store, and returns the products of one page of results, each with its price, its price before a discount when the card shows one, and its picture, with the total count and whether a next page exists. Sort by relevance or price; page through with page. An empty list means Cielo found nothing.

- Site: cielo.co.za
- Address: `reduck/cielo.co.za/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cielo.co.za/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional)

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Cielo furniture products" do?

Searches cielo.co.za, the South African furniture store, and returns the products of one page of results, each with its price, its price before a discount when the card shows one, and its picture, with the total count and whether a next page exists. Sort by relevance or price; page through with page. An empty list means Cielo found nothing.

### How do I automatically search Cielo furniture products on cielo.co.za?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/search-products

### Is there a cielo.co.za API to search Cielo furniture products?

You do not need one. "Search Cielo furniture products" drives the real cielo.co.za pages in a browser, so it works whether or not cielo.co.za offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to cielo.co.za?

No. It only uses pages of cielo.co.za that are reachable without signing in.

### Does it change anything on cielo.co.za, or only read data?

It only reads. It looks things up on cielo.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cielo.co.za/search-products
