# Search Elgiganten products

Automatically search Elgiganten products on elgiganten.se. Search elgiganten.se (Sweden) by free text. Returns the first page of results (up to 48 products) in the page's order, each with its article number, name, link, price in SEK, picture, rating, review count and stock line as the card shows them, and total_results, the number of matching products. A search with no match returns an empty list.

- Site: elgiganten.se
- Address: `reduck/elgiganten.se/search-products`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/search-products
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

### What does "Search Elgiganten products" do?

Search elgiganten.se (Sweden) by free text. Returns the first page of results (up to 48 products) in the page's order, each with its article number, name, link, price in SEK, picture, rating, review count and stock line as the card shows them, and total_results, the number of matching products. A search with no match returns an empty list.

### How do I automatically search Elgiganten products on elgiganten.se?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/search-products

### Is there a elgiganten.se API to search Elgiganten products?

You do not need one. "Search Elgiganten products" drives the real elgiganten.se pages in a browser, so it works whether or not elgiganten.se offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency, total_results.

### Do I need to be logged in to elgiganten.se?

No. It only uses pages of elgiganten.se that are reachable without signing in.

### Does it change anything on elgiganten.se, or only read data?

It only reads. It looks things up on elgiganten.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.se/search-products
