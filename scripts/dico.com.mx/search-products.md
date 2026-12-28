# Search Muebles Dico products

Automatically search Muebles Dico products on dico.com.mx. Search the furniture of Muebles Dico (dico.com.mx) by free text, in one of its regional stores, sorted by relevance or price. Returns one page of 40 results: each product's URL, name, price to pay, the struck-through special and regular prices with their labels as the page writes them, currency (MXN), picture, what the set includes and its colour variants, plus the total count and whether a next page exists. An empty list when the store says the search found nothing. When the site answers a search with a product page, that one product is returned.

- Site: dico.com.mx
- Address: `reduck/dico.com.mx/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dico.com.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/search-products
```

## Input

- `query` (string, required): Free-text search.
- `page` (integer, optional): Result page, 40 results a page.
- `sort` (string, optional): Sort order, as the page's sorter offers it.
- `store` (string, optional): The regional store of dico.com.mx, as the site's city picker sets it: df (CDMX, Estado de México, Hidalgo, Morelos and others) or oriente (Chiapas, Guerrero and others). Prices can differ between stores.
- `direction` (string, optional): Sort direction. Default: the site's own for the sort.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `store` (string, optional)

## FAQ

### What does "Search Muebles Dico products" do?

Search the furniture of Muebles Dico (dico.com.mx) by free text, in one of its regional stores, sorted by relevance or price. Returns one page of 40 results: each product's URL, name, price to pay, the struck-through special and regular prices with their labels as the page writes them, currency (MXN), picture, what the set includes and its colour variants, plus the total count and whether a next page exists. An empty list when the store says the search found nothing. When the site answers a search with a product page, that one product is returned.

### How do I automatically search Muebles Dico products on dico.com.mx?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/search-products

### Is there a dico.com.mx API to search Muebles Dico products?

You do not need one. "Search Muebles Dico products" drives the real dico.com.mx pages in a browser, so it works whether or not dico.com.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, store, direction.

### What does it return?

It returns url, page, items, query, store, total, currency, has_next_page.

### Do I need to be logged in to dico.com.mx?

No. It only uses pages of dico.com.mx that are reachable without signing in.

### Does it change anything on dico.com.mx, or only read data?

It only reads. It looks things up on dico.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dico.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dico.com.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dico.com.mx/search-products
