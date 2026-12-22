# Search Euronics Italy products

Automatically search Euronics Italy products on euronics.it. Search euronics.it by free text, with the site's sort (relevance, lowest or highest price) and page (48 products a page). Returns the page of results the site shows: for each product its id, name, link, price and currency, crossed-out previous price, recommended price, discount, badges, picture and online availability line, plus has_next_page. Euronics often answers a search with a category or brand page: the script then returns the products of that page, and url says which page it was. A search that matches nothing returns an empty list. Euronics shows no rating, delivery price or condition on its result cards, so those fields are null.

- Site: euronics.it
- Address: `reduck/euronics.it/search-products`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.it/search-products
```

## Input

- `query` (string, required): What to search, as typed in the search box.
- `page` (integer, optional)
- `sort` (string, optional): relevance (Rilevanza), price_asc (Dal prezzo più basso) or price_desc (Dal prezzo più alto).

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Search Euronics Italy products" do?

Search euronics.it by free text, with the site's sort (relevance, lowest or highest price) and page (48 products a page). Returns the page of results the site shows: for each product its id, name, link, price and currency, crossed-out previous price, recommended price, discount, badges, picture and online availability line, plus has_next_page. Euronics often answers a search with a category or brand page: the script then returns the products of that page, and url says which page it was. A search that matches nothing returns an empty list. Euronics shows no rating, delivery price or condition on its result cards, so those fields are null.

### How do I automatically search Euronics Italy products on euronics.it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/search-products

### Is there a euronics.it API to search Euronics Italy products?

You do not need one. "Search Euronics Italy products" drives the real euronics.it pages in a browser, so it works whether or not euronics.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to euronics.it?

No. It only uses pages of euronics.it that are reachable without signing in.

### Does it change anything on euronics.it, or only read data?

It only reads. It looks things up on euronics.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.it/search-products
