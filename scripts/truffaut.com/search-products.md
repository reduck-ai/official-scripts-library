# Search Truffaut products

Automatically search Truffaut products on truffaut.com. Search the Truffaut French store (truffaut.com), plants, garden, pets and home, by free text and return one page of results in the site's own order, 48 a page: the total result count, has_next_page, and for each product its product id, reference, name, brand, link, price and former price in euros (taxes included), online availability, the seller line, whether Truffaut or a marketplace seller sells it, categories and image. The site also puts advice articles among the results: they keep their place, with kind article and no product id. Prices are those a new guest sees online, with no store chosen. Stop paging when has_next_page is false; a page past the last one returns an empty list. A search with no match returns an empty list. Pass a product id to Get Truffaut product or Get Truffaut product offers.

- Site: truffaut.com
- Address: `reduck/truffaut.com/search-products`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/truffaut.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/truffaut.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example "terreau" or "parasol".
- `page` (integer, optional): Result page, 48 products a page. Stop when has_next_page is false.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Truffaut products" do?

Search the Truffaut French store (truffaut.com), plants, garden, pets and home, by free text and return one page of results in the site's own order, 48 a page: the total result count, has_next_page, and for each product its product id, reference, name, brand, link, price and former price in euros (taxes included), online availability, the seller line, whether Truffaut or a marketplace seller sells it, categories and image. The site also puts advice articles among the results: they keep their place, with kind article and no product id. Prices are those a new guest sees online, with no store chosen. Stop paging when has_next_page is false; a page past the last one returns an empty list. A search with no match returns an empty list. Pass a product id to Get Truffaut product or Get Truffaut product offers.

### How do I automatically search Truffaut products on truffaut.com?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/search-products

### Is there a truffaut.com API to search Truffaut products?

You do not need one. "Search Truffaut products" drives the real truffaut.com pages in a browser, so it works whether or not truffaut.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to truffaut.com?

No. It only uses pages of truffaut.com that are reachable without signing in.

### Does it change anything on truffaut.com, or only read data?

It only reads. It looks things up on truffaut.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/truffaut.com/search-products
