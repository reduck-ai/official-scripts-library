# Search JustinGames products

Automatically search JustinGames products on justingames.nl. Search the JustinGames.nl shop (second-hand games and consoles, Netherlands) by free text, with its sort orders. Returns one page of up to 50 results: each product's id, name, URL, price in euros, the struck-through price before a discount when the card shows one, picture and short description, plus has_next_page. An empty items list means the shop found nothing for the query.

- Site: justingames.nl
- Address: `reduck/justingames.nl/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/justingames.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/justingames.nl/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page (50 results a page). has_next_page says when to stop.
- `sort` (string, optional): Sort order as the shop offers it: popularity (Populariteit, the default), price-asc (Laagste prijs), price-desc (Hoogste prijs), name-asc (A - Z), name-desc (Z - A), newest (Nieuw - Oud), oldest (Oud - Nieuw).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: the shop's prices are in euros.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search JustinGames products" do?

Search the JustinGames.nl shop (second-hand games and consoles, Netherlands) by free text, with its sort orders. Returns one page of up to 50 results: each product's id, name, URL, price in euros, the struck-through price before a discount when the card shows one, picture and short description, plus has_next_page. An empty items list means the shop found nothing for the query.

### How do I automatically search JustinGames products on justingames.nl?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/search-products

### Is there a justingames.nl API to search JustinGames products?

You do not need one. "Search JustinGames products" drives the real justingames.nl pages in a browser, so it works whether or not justingames.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to justingames.nl?

No. It only uses pages of justingames.nl that are reachable without signing in.

### Does it change anything on justingames.nl, or only read data?

It only reads. It looks things up on justingames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/justingames.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/justingames.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/justingames.nl/search-products
