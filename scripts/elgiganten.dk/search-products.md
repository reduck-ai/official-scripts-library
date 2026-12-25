# Search Elgiganten Denmark products

Automatically search Elgiganten Denmark products on elgiganten.dk. Search elgiganten.dk (Denmark) by free text. Returns the first page of results (up to 48 products) in the page's order, each with its article number, name, link, price and earlier price in DKK, the line under the price (lowest price in 6 months, subscription or campaign line), picture, rating, review count, stock line, brand and seller as the card shows them, and total_results, the number of matching products. A search with no match returns an empty list.

- Site: elgiganten.dk
- Address: `reduck/elgiganten.dk/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.dk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/search-products
```

## Input

- `query` (string, required): Free-text search query.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Elgiganten Denmark products" do?

Search elgiganten.dk (Denmark) by free text. Returns the first page of results (up to 48 products) in the page's order, each with its article number, name, link, price and earlier price in DKK, the line under the price (lowest price in 6 months, subscription or campaign line), picture, rating, review count, stock line, brand and seller as the card shows them, and total_results, the number of matching products. A search with no match returns an empty list.

### How do I automatically search Elgiganten Denmark products on elgiganten.dk?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/search-products

### Is there a elgiganten.dk API to search Elgiganten Denmark products?

You do not need one. "Search Elgiganten Denmark products" drives the real elgiganten.dk pages in a browser, so it works whether or not elgiganten.dk offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to elgiganten.dk?

No. It only uses pages of elgiganten.dk that are reachable without signing in.

### Does it change anything on elgiganten.dk, or only read data?

It only reads. It looks things up on elgiganten.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.dk/search-products
