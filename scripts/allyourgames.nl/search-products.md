# Search AllYourGames.nl products

Automatically search AllYourGames.nl products on allyourgames.nl. Search the AllYourGames.nl games shop by free-text query, with the shop's sort, price range, brand and the filters of its left column (platform, genre, age), one page at a time. Returns the total count, the page and page count, the filters the search offers with their ids, and the products: name, URL, price in euros, pictures, labels as the shop writes them (for example "KERST DEAL", "SALE" or a release date), stock line and delivery line. A search with no match returns an empty list. When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: allyourgames.nl
- Address: `reduck/allyourgames.nl/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allyourgames.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page; pages says how many there are.
- `sort` (string, optional): Sort order: popular (most viewed, the default), newest, lowest (price ascending), highest (price descending), asc (name A-Z), desc (name Z-A).
- `brand` (integer, optional): A brand id.
- `limit` (integer, optional): Products per page, as the shop offers.
- `filters` (array, optional): Filter value ids from filters of an earlier call with the same query (for example the id of Platform: Nintendo Switch 2).
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `pages` (integer, required)
- `query` (string, required)
- `total` (integer, required)
- `filters` (array, required)
- `currency` (string, required)

## FAQ

### What does "Search AllYourGames.nl products" do?

Search the AllYourGames.nl games shop by free-text query, with the shop's sort, price range, brand and the filters of its left column (platform, genre, age), one page at a time. Returns the total count, the page and page count, the filters the search offers with their ids, and the products: name, URL, price in euros, pictures, labels as the shop writes them (for example "KERST DEAL", "SALE" or a release date), stock line and delivery line. A search with no match returns an empty list. When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search AllYourGames.nl products on allyourgames.nl?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/search-products

### Is there a allyourgames.nl API to search AllYourGames.nl products?

You do not need one. "Search AllYourGames.nl products" drives the real allyourgames.nl pages in a browser, so it works whether or not allyourgames.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, pages, query, total, filters, currency.

### Do I need to be logged in to allyourgames.nl?

No. It only uses pages of allyourgames.nl that are reachable without signing in.

### Does it change anything on allyourgames.nl, or only read data?

It only reads. It looks things up on allyourgames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allyourgames.nl/search-products
