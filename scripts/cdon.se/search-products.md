# Search CDON products

Automatically search CDON products on cdon.se. Search cdon.se (Sweden) by free text, with the site's sort order and page. Returns one page of up to 48 results: total, page, has_next_page, currency (SEK) and items, each with url, id, name, brand, price, list_price (the "Tidigare lägsta pris" the card shows), discount, pictures, rating and review count, the delivery date the card shows, and the card's badges. Sponsored cards that the page mixes in are not returned. A search with no match returns an empty list. CDON has no delivery place picker: ships_to is null and prices are for Sweden.

- Site: cdon.se
- Address: `reduck/cdon.se/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdon.se/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdon.se/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page.
- `sort` (string, optional): Sort order: relevance (Relevans), sales desc (Bästsäljare), price asc (Lägsta pris), price desc (Högsta pris), shipping asc (Snabbast leveranstid), rating desc (Kundbetyg).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `corrected_query` (string | null, optional)

## FAQ

### What does "Search CDON products" do?

Search cdon.se (Sweden) by free text, with the site's sort order and page. Returns one page of up to 48 results: total, page, has_next_page, currency (SEK) and items, each with url, id, name, brand, price, list_price (the "Tidigare lägsta pris" the card shows), discount, pictures, rating and review count, the delivery date the card shows, and the card's badges. Sponsored cards that the page mixes in are not returned. A search with no match returns an empty list. CDON has no delivery place picker: ships_to is null and prices are for Sweden.

### How do I automatically search CDON products on cdon.se?

Ask an AI agent connected to Reduck to run reduck/cdon.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/search-products

### Is there a cdon.se API to search CDON products?

You do not need one. "Search CDON products" drives the real cdon.se pages in a browser, so it works whether or not cdon.se offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, items, query, total, currency, has_next_page, corrected_query.

### Do I need to be logged in to cdon.se?

No. It only uses pages of cdon.se that are reachable without signing in.

### Does it change anything on cdon.se, or only read data?

It only reads. It looks things up on cdon.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdon.se/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdon.se/search-products
