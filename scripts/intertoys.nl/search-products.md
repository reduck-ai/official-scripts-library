# Search Intertoys products

Automatically search Intertoys products on intertoys.nl. Search the products of Intertoys.nl by text, one page of 36 results at a time, with the site's sort orders and its filters (category, brand, brand series, theme, age, colour, character). Each result has its name, URL, article number, price, price before discount, EUR, picture, stock flag, sale flag, brand, rating and review count. Returns the total count and the filters the site offers for this search, each with the value to pass back in filters. A search with no match returns an empty list.

- Site: intertoys.nl
- Address: `reduck/intertoys.nl/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intertoys.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): relevance (Relevantie), title asc (Naam), price asc (Prijs laag naar hoog), price desc (Prijs hoog naar laag).
- `filters` (array, optional): Values from the query field of the filters this script returns, for example "brand:LEGO" or "extraData.brand_serie:Star Wars".

## Output

- `items` (array, required)
- `total` (integer, required)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Intertoys products" do?

Search the products of Intertoys.nl by text, one page of 36 results at a time, with the site's sort orders and its filters (category, brand, brand series, theme, age, colour, character). Each result has its name, URL, article number, price, price before discount, EUR, picture, stock flag, sale flag, brand, rating and review count. Returns the total count and the filters the site offers for this search, each with the value to pass back in filters. A search with no match returns an empty list.

### How do I automatically search Intertoys products on intertoys.nl?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/search-products

### Is there a intertoys.nl API to search Intertoys products?

You do not need one. "Search Intertoys products" drives the real intertoys.nl pages in a browser, so it works whether or not intertoys.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to intertoys.nl?

No. It only uses pages of intertoys.nl that are reachable without signing in.

### Does it change anything on intertoys.nl, or only read data?

It only reads. It looks things up on intertoys.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intertoys.nl/search-products
