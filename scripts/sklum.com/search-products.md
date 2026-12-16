# Search Sklum products

Automatically search Sklum products on sklum.com. Search the Sklum France furniture store and get products with prices in euros, stock and dimensions.

- Site: sklum.com
- Address: `reduck/sklum.com/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Use it to find furniture or decoration and compare prices. You get one page of 24 products with the total count. Each product shows one variant, its price, reduced price, shipping text and how many variants it has. For every variant, use the Get Sklum product script. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sklum.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sklum.com/search-products
```

## Input

- `query` (string, required): Free text, as typed in the Sklum search box (French works best), e.g. chaise or table basse.
- `page` (integer, optional): Result page, from 1. 24 products a page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "Search Sklum products" do?

Search the Sklum France furniture and decoration store (sklum.com/fr, prices in euros) by free text, as the site's search box does. Returns one page of 24 products with the total count, page count and has_next_page: for each, its product id, the variant shown (colour or finish) with its offer_id, name, collection, link, price and list price when it is reduced, whether it is in stock with the site's shipping text, how many variants it has, its dimensions and image. A search with no match, or a page past the last one, returns an empty list. Pass product_id to Get Sklum product for every variant.

### How do I automatically search Sklum products on sklum.com?

Ask an AI agent connected to Reduck to run reduck/sklum.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/search-products

### Is there a sklum.com API to search Sklum products?

You do not need one. "Search Sklum products" drives the real sklum.com pages in a browser, so it works whether or not sklum.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to sklum.com?

No. It only uses pages of sklum.com that are reachable without signing in.

### Does it change anything on sklum.com, or only read data?

It only reads. It looks things up on sklum.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sklum.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sklum.com/search-products
