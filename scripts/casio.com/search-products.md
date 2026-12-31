# Search Casio products (casio.com Portugal)

Automatically search Casio products (casio.com Portugal) on casio.com. Search the official Casio online store of Portugal (casio.com/pt) and return one page of 40 products: name, model code (SKU), URL, pictures, price and price before a discount in euros, whether it is in stock online, the store's label on the card (such as members only), series and category. Pass page for the next page; total_count gives the number of matches. A search with no match returns an empty list. The store delivers in mainland Portugal only.

- Site: casio.com
- Address: `reduck/casio.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casio.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the store's search box (a model code such as GW-M5610, or words).
- `page` (integer, optional): Page of 40 results, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `total_count` (integer | null, required)
- `total_pages` (integer | null, required)

## FAQ

### What does "Search Casio products (casio.com Portugal)" do?

Search the official Casio online store of Portugal (casio.com/pt) and return one page of 40 products: name, model code (SKU), URL, pictures, price and price before a discount in euros, whether it is in stock online, the store's label on the card (such as members only), series and category. Pass page for the next page; total_count gives the number of matches. A search with no match returns an empty list. The store delivers in mainland Portugal only.

### How do I automatically search Casio products (casio.com Portugal) on casio.com?

Ask an AI agent connected to Reduck to run reduck/casio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casio.com/search-products

### Is there a casio.com API to search Casio products (casio.com Portugal)?

You do not need one. "Search Casio products (casio.com Portugal)" drives the real casio.com pages in a browser, so it works whether or not casio.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_count, total_pages.

### Do I need to be logged in to casio.com?

No. It only uses pages of casio.com that are reachable without signing in.

### Does it change anything on casio.com, or only read data?

It only reads. It looks things up on casio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casio.com/search-products
