# Search Ochsner Sport products

Automatically search Ochsner Sport products on ochsnersport.ch. Search the Ochsner Sport store: product, brand, color, price in Swiss francs, rating and stock.

- Site: ochsnersport.ch
- Address: `reduck/ochsnersport.ch/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find sports products on ochsnersport.ch. Results come 24 a page, with the total count. Each product has an id that the Get Ochsner Sport product script takes. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ochsnersport.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/search-products
```

## Input

- `query` (string, required): Free text, as typed in the Ochsner Sport search box (French works best), e.g. chaussettes or veste de ski.
- `page` (integer, optional): Result page, from 1. 24 products a page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search Ochsner Sport products" do?

Search the Ochsner Sport Swiss sports store (ochsnersport.ch, French site, prices in Swiss francs) by free text, as the site's search page does. Returns one page of 24 products with the total count, page count and has_next_page: for each, its product id (for Get Ochsner Sport product), link, name, brand, color, product type, lowest and highest price and the price before a reduction in CHF, rating, whether it is in stock or new, and image. A search with no match, or a page past the last one, returns an empty list.

### How do I automatically search Ochsner Sport products on ochsnersport.ch?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/search-products

### Is there a ochsnersport.ch API to search Ochsner Sport products?

You do not need one. "Search Ochsner Sport products" drives the real ochsnersport.ch pages in a browser, so it works whether or not ochsnersport.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to ochsnersport.ch?

No. It only uses pages of ochsnersport.ch that are reachable without signing in.

### Does it change anything on ochsnersport.ch, or only read data?

It only reads. It looks things up on ochsnersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ochsnersport.ch/search-products
