# Search digitec.ch products

Automatically search digitec.ch products on digitec.ch. Search digitec.ch by free text and get the first page of results (up to 60), in the site's relevance order: each product's id, name, brand, URL, price in CHF, the struck price the card shows (before a sale, or last price new for a used item) with its rebate, badges, offer type (sold by digitec, by a partner, or used), condition, promotion stock, volume price, rating, review count, category and pictures. Also returns the total count of matches and whether more pages exist. The card shows availability only as an icon, so availability is null here: Get digitec.ch product gives the stock and delivery lines. When digitec refuses this browser, the run fails with cause "blocked": run it again from another browser.

- Site: digitec.ch
- Address: `reduck/digitec.ch/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/digitec.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/digitec.ch/search-products
```

## Input

- `query` (string, required): Free-text search query.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `total_count` (integer | null, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search digitec.ch products" do?

Search digitec.ch by free text and get the first page of results (up to 60), in the site's relevance order: each product's id, name, brand, URL, price in CHF, the struck price the card shows (before a sale, or last price new for a used item) with its rebate, badges, offer type (sold by digitec, by a partner, or used), condition, promotion stock, volume price, rating, review count, category and pictures. Also returns the total count of matches and whether more pages exist. The card shows availability only as an icon, so availability is null here: Get digitec.ch product gives the stock and delivery lines. When digitec refuses this browser, the run fails with cause "blocked": run it again from another browser.

### How do I automatically search digitec.ch products on digitec.ch?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/search-products

### Is there a digitec.ch API to search digitec.ch products?

You do not need one. "Search digitec.ch products" drives the real digitec.ch pages in a browser, so it works whether or not digitec.ch offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, items, query, currency, total_count, has_next_page.

### Do I need to be logged in to digitec.ch?

No. It only uses pages of digitec.ch that are reachable without signing in.

### Does it change anything on digitec.ch, or only read data?

It only reads. It looks things up on digitec.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/digitec.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitec.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/digitec.ch/search-products
