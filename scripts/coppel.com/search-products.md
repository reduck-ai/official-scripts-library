# Search Coppel products

Automatically search Coppel products on coppel.com. Search coppel.com (Mexico) by free text, with Coppel's sort order and page. Returns one page of up to 24 results: query, page, url, total_results, has_next_page, currency (MXN) and items (id, url, name, brand, price, list_price, badges, seller, images, installment, ships_to_home, store_pickup, and the shared product fields). Coppel's cards show no rating, stock or delivery line, so those fields are null. An empty list means Coppel found nothing for the query.

- Site: coppel.com
- Address: `reduck/coppel.com/search-products`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coppel.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coppel.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "lavadora".
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order as Coppel names it: 0 Relevancia (default), 3 Menor precio, 4 Mayor precio, 2 Nombre A-Z.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ISO 4217 code of every price: MXN.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Coppel products" do?

Search coppel.com (Mexico) by free text, with Coppel's sort order and page. Returns one page of up to 24 results: query, page, url, total_results, has_next_page, currency (MXN) and items (id, url, name, brand, price, list_price, badges, seller, images, installment, ships_to_home, store_pickup, and the shared product fields). Coppel's cards show no rating, stock or delivery line, so those fields are null. An empty list means Coppel found nothing for the query.

### How do I automatically search Coppel products on coppel.com?

Ask an AI agent connected to Reduck to run reduck/coppel.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/search-products

### Is there a coppel.com API to search Coppel products?

You do not need one. "Search Coppel products" drives the real coppel.com pages in a browser, so it works whether or not coppel.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to coppel.com?

No. It only uses pages of coppel.com that are reachable without signing in.

### Does it change anything on coppel.com, or only read data?

It only reads. It looks things up on coppel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coppel.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coppel.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coppel.com/search-products
