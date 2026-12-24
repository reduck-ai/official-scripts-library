# Search Lider products

Automatically search Lider products on lider.cl. Search Lider (Walmart Chile, lider.cl) by free-text query, with Lider's sort orders and a page number. Returns one page of results (about 40): each product's id, name, URL, brand, seller, price in Chilean pesos, price before a discount and the saving as Lider writes it, unit price, picture, badge (for example "Rebaja"), rating and review count, availability, pickup and delivery lines as the card shows them, and whether it is sponsored. has_next_page is false on the last page and when nothing matches.

- Site: lider.cl
- Address: `reduck/lider.cl/search-products`
- Updated: 2026-12-21 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lider.cl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lider.cl/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "leche".
- `page` (integer, optional): Result page (about 40 results a page). has_next_page says when to stop.
- `sort` (string, optional): Sort order: best_match (most relevant, the default), price_low (lowest price first), price_high (highest price first).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): CLP: every price is in Chilean pesos.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Lider products" do?

Search Lider (Walmart Chile, lider.cl) by free-text query, with Lider's sort orders and a page number. Returns one page of results (about 40): each product's id, name, URL, brand, seller, price in Chilean pesos, price before a discount and the saving as Lider writes it, unit price, picture, badge (for example "Rebaja"), rating and review count, availability, pickup and delivery lines as the card shows them, and whether it is sponsored. has_next_page is false on the last page and when nothing matches.

### How do I automatically search Lider products on lider.cl?

Ask an AI agent connected to Reduck to run reduck/lider.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/search-products

### Is there a lider.cl API to search Lider products?

You do not need one. "Search Lider products" drives the real lider.cl pages in a browser, so it works whether or not lider.cl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to lider.cl?

No. It only uses pages of lider.cl that are reachable without signing in.

### Does it change anything on lider.cl, or only read data?

It only reads. It looks things up on lider.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lider.cl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lider.cl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lider.cl/search-products
