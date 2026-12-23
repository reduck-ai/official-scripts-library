# Search Interdiscount products

Automatically search Interdiscount products on interdiscount.ch. Search Interdiscount (Switzerland) by free text, with its sort orders and paging (24 results a page). Returns query, page, total_results, number_of_pages, currency (CHF) and items: code, name, brand, url, price, list_price (the "statt" price) and savings when the product is reduced, promotion labels, images, availability as the card writes it ("Verfügbar", "Längere Lieferzeit"), rating, review_count, category and energy class. A search with no match returns an empty list.

- Site: interdiscount.ch
- Address: `reduck/interdiscount.ch/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/interdiscount.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): relevance (Bestes Ergebnis), onlineDate (Neuste Produkte), price_asc, price_desc, rating (Beste Bewertung), availability (Schnellste Lieferung).

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `total_results` (integer, optional)
- `number_of_pages` (integer, optional)

## FAQ

### What does "Search Interdiscount products" do?

Search Interdiscount (Switzerland) by free text, with its sort orders and paging (24 results a page). Returns query, page, total_results, number_of_pages, currency (CHF) and items: code, name, brand, url, price, list_price (the "statt" price) and savings when the product is reduced, promotion labels, images, availability as the card writes it ("Verfügbar", "Längere Lieferzeit"), rating, review_count, category and energy class. A search with no match returns an empty list.

### How do I automatically search Interdiscount products on interdiscount.ch?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/search-products

### Is there a interdiscount.ch API to search Interdiscount products?

You do not need one. "Search Interdiscount products" drives the real interdiscount.ch pages in a browser, so it works whether or not interdiscount.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, items, query, currency, total_results, number_of_pages.

### Do I need to be logged in to interdiscount.ch?

No. It only uses pages of interdiscount.ch that are reachable without signing in.

### Does it change anything on interdiscount.ch, or only read data?

It only reads. It looks things up on interdiscount.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/interdiscount.ch/search-products
