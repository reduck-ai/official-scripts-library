# Search GAMMA.nl products

Automatically search GAMMA.nl products on gamma.nl. Search the products of GAMMA Netherlands (gamma.nl) by free text, one page of results at a time (24 a page). Each result has its id, name, URL, price in euros, struck-through price when shown, picture, average rating and review count, the promotion line of its card (for example "met GAMMA Voordeelpas · ACTIE") and its badges. GAMMA can answer a search with a category page: its products are returned then, and url says which page it was. An empty list means GAMMA found nothing. A search that GAMMA sends to an advice page with no product list fails with an error that gives that page.

- Site: gamma.nl
- Address: `reduck/gamma.nl/search-products`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamma.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamma.nl/search-products
```

## Input

- `query` (string, required): Free-text search, in Dutch (for example boormachine), or an EAN.
- `page` (integer, optional): Result page. has_next_page says when to stop.

## Output

- `url` (string, required): The page GAMMA showed for the search: its search page, or the category page it sent the search to.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search GAMMA.nl products" do?

Search the products of GAMMA Netherlands (gamma.nl) by free text, one page of results at a time (24 a page). Each result has its id, name, URL, price in euros, struck-through price when shown, picture, average rating and review count, the promotion line of its card (for example "met GAMMA Voordeelpas · ACTIE") and its badges. GAMMA can answer a search with a category page: its products are returned then, and url says which page it was. An empty list means GAMMA found nothing. A search that GAMMA sends to an advice page with no product list fails with an error that gives that page.

### How do I automatically search GAMMA.nl products on gamma.nl?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/search-products

### Is there a gamma.nl API to search GAMMA.nl products?

You do not need one. "Search GAMMA.nl products" drives the real gamma.nl pages in a browser, so it works whether or not gamma.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to gamma.nl?

No. It only uses pages of gamma.nl that are reachable without signing in.

### Does it change anything on gamma.nl, or only read data?

It only reads. It looks things up on gamma.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamma.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamma.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamma.nl/search-products
