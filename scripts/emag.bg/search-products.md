# Search emag.bg products

Automatically search emag.bg products on emag.bg. Search emag.bg by free-text query and return one page of results in emag's own order: the total result count, whether a next page exists, and the items (product code, product id, offer id, name, link, price in euro, recommended retail price (ПЦД) or earlier price when the card shows one, picture, rating, review count, stock line, badges, category). Promoted products that the page adds after it loads are not included. A query the site cannot match returns an empty list; for a nonsense query the site can still show loosely related products. Pass a product code or link to Get emag.bg product.

- Site: emag.bg
- Address: `reduck/emag.bg/search-products`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emag.bg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emag.bg/search-products
```

## Input

- `query` (string, required): Free-text search, for example samsung galaxy. The site is in Bulgarian; brand names and Bulgarian terms match best.
- `page` (integer, optional): Result page, 1 for the first. About 60 products per page. Stop when has_next_page is false.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of products the site says match.

## FAQ

### What does "Search emag.bg products" do?

Search emag.bg by free-text query and return one page of results in emag's own order: the total result count, whether a next page exists, and the items (product code, product id, offer id, name, link, price in euro, recommended retail price (ПЦД) or earlier price when the card shows one, picture, rating, review count, stock line, badges, category). Promoted products that the page adds after it loads are not included. A query the site cannot match returns an empty list; for a nonsense query the site can still show loosely related products. Pass a product code or link to Get emag.bg product.

### How do I automatically search emag.bg products on emag.bg?

Ask an AI agent connected to Reduck to run reduck/emag.bg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/search-products

### Is there a emag.bg API to search emag.bg products?

You do not need one. "Search emag.bg products" drives the real emag.bg pages in a browser, so it works whether or not emag.bg offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to emag.bg?

No. It only uses pages of emag.bg that are reachable without signing in.

### Does it change anything on emag.bg, or only read data?

It only reads. It looks things up on emag.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emag.bg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emag.bg/search-products
