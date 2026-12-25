# Search Elektra products

Automatically search Elektra products on elektra.mx. Search the products of elektra.mx (Mexico, in Spanish) by free text, one page at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock flag, category and EAN. Optional: a sort as the site offers it, filters as the site's facets (brand, category, seller, color), a page and a page size. For some words Elektra opens one of its category pages instead of results: the products are then those of that page, and page_url names it. A result card shows no delivery, stock line or rating, so these fields are null: Get Elektra product gives the delivery. zipCode sets the postcode of the site's picker, which ships_to names; prices do not depend on it. An empty list means Elektra has no match.

- Site: elektra.mx
- Address: `reduck/elektra.mx/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elektra.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elektra.mx/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results, from 1.
- `sort` (string, optional): The order of the results, as the site's sort menu offers it.
- `limit` (integer, optional): Products per page.
- `filters` (array, optional): Facets as key/value, the site's filters: brand/mabe, category-1/linea-blanca, sellername/elektra, color/negro.
- `zipCode` (string, optional): A Mexican postcode, as the site's place picker takes it.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `page_url` (string, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search Elektra products" do?

Search the products of elektra.mx (Mexico, in Spanish) by free text, one page at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, seller, pictures, stock flag, category and EAN. Optional: a sort as the site offers it, filters as the site's facets (brand, category, seller, color), a page and a page size. For some words Elektra opens one of its category pages instead of results: the products are then those of that page, and page_url names it. A result card shows no delivery, stock line or rating, so these fields are null: Get Elektra product gives the delivery. zipCode sets the postcode of the site's picker, which ships_to names; prices do not depend on it. An empty list means Elektra has no match.

### How do I automatically search Elektra products on elektra.mx?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/search-products

### Is there a elektra.mx API to search Elektra products?

You do not need one. "Search Elektra products" drives the real elektra.mx pages in a browser, so it works whether or not elektra.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns page, items, query, total, currency, page_url, ships_to, has_next_page.

### Do I need to be logged in to elektra.mx?

No. It only uses pages of elektra.mx that are reachable without signing in.

### Does it change anything on elektra.mx, or only read data?

It only reads. It looks things up on elektra.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elektra.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elektra.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elektra.mx/search-products
