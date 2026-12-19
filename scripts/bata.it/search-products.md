# Search Bata Italy products

Automatically search Bata Italy products on bata.it. Search the Italian Bata store (bata.it, served from bata.com/it) by free text, with its sort orders and pages of 24 results. Returns query, page, url, total, has_next_page, currency (EUR) and items: id, name, brand, url, price, list_price (struck-through price), discount, promotion, labels, colors, images. Bata shows no rating, stock or delivery line on its results, so those fields are null. Bata answers a query with no exact match with related products, as its page does. When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: bata.it
- Address: `reduck/bata.it/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bata.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bata.it/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance__descending (Raccomandati, the default), salesVelocityWeek__descending (Più venduti), newArrival__descending (Novità), effectivePrice__ascending (Prezzo crescente), effectivePrice__descending (Prezzo decrescente).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total` (integer | null, optional)

## FAQ

### What does "Search Bata Italy products" do?

Search the Italian Bata store (bata.it, served from bata.com/it) by free text, with its sort orders and pages of 24 results. Returns query, page, url, total, has_next_page, currency (EUR) and items: id, name, brand, url, price, list_price (struck-through price), discount, promotion, labels, colors, images. Bata shows no rating, stock or delivery line on its results, so those fields are null. Bata answers a query with no exact match with related products, as its page does. When Bata refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Bata Italy products on bata.it?

Ask an AI agent connected to Reduck to run reduck/bata.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/search-products

### Is there a bata.it API to search Bata Italy products?

You do not need one. "Search Bata Italy products" drives the real bata.it pages in a browser, so it works whether or not bata.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, title, total, currency, has_next_page.

### Do I need to be logged in to bata.it?

No. It only uses pages of bata.it that are reachable without signing in.

### Does it change anything on bata.it, or only read data?

It only reads. It looks things up on bata.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bata.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bata.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bata.it/search-products
