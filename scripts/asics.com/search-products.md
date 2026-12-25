# Search ASICS Singapore products

Automatically search ASICS Singapore products on asics.com. Search the ASICS Singapore store (asics.com/sg) by free text, with its sort orders, 24 results a page. Each result has its style code (id, which get-product takes), URL, name, the line under it (for example Men's Running Shoes), price in Singapore dollars and the price before a discount, picture, badges (Sale, New), colour count, sold-out mark, rating and review count. total is the result count the store shows, and has_next_page says whether more pages follow. A search that names one product's exact style code opens that product: it is then the one result. An empty list means the store found nothing.

- Site: asics.com
- Address: `reduck/asics.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asics.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asics.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example gel-kayano.
- `page` (integer, optional): Result page, 24 results a page.
- `sort` (string, optional): Sort order, as the store names it: Featured Launch (Featured), Most Popular, Newest, Low to High (price), High to Low (price), alpha_A-Z, alpha_Z-A. Default: the store's relevance.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)

## FAQ

### What does "Search ASICS Singapore products" do?

Search the ASICS Singapore store (asics.com/sg) by free text, with its sort orders, 24 results a page. Each result has its style code (id, which get-product takes), URL, name, the line under it (for example Men's Running Shoes), price in Singapore dollars and the price before a discount, picture, badges (Sale, New), colour count, sold-out mark, rating and review count. total is the result count the store shows, and has_next_page says whether more pages follow. A search that names one product's exact style code opens that product: it is then the one result. An empty list means the store found nothing.

### How do I automatically search ASICS Singapore products on asics.com?

Ask an AI agent connected to Reduck to run reduck/asics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/search-products

### Is there a asics.com API to search ASICS Singapore products?

You do not need one. "Search ASICS Singapore products" drives the real asics.com pages in a browser, so it works whether or not asics.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to asics.com?

No. It only uses pages of asics.com that are reachable without signing in.

### Does it change anything on asics.com, or only read data?

It only reads. It looks things up on asics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asics.com/search-products
