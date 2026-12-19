# Search Dillard's products

Automatically search Dillard's products on dillards.com. Search Dillard's by free text, with its sort orders and paging (96 products a page). Returns the total count, the page and the page count, and the products of that page: id and URL (which Get Dillard's product takes), name, brand, item number, price in US dollars (the lowest of a range, with the highest beside it), the price before a reduction with its label (for example "Permanently Reduced"), images, rating, review count, badges (for example "Dillard's Exclusive") and colors. A search that names a category opens that category, whose products are returned. A search with no match returns an empty list. Prices are those of the US store.

- Site: dillards.com
- Address: `reduck/dillards.com/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dillards.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in Dillard's search box.
- `page` (integer, optional)
- `sort` (string, optional): Dillard's sort orders: Popular Items, Price Low To High, Price High To Low, Top Rated, Newest, Sale.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)
- `page_count` (integer | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Dillard's products" do?

Search Dillard's by free text, with its sort orders and paging (96 products a page). Returns the total count, the page and the page count, and the products of that page: id and URL (which Get Dillard's product takes), name, brand, item number, price in US dollars (the lowest of a range, with the highest beside it), the price before a reduction with its label (for example "Permanently Reduced"), images, rating, review count, badges (for example "Dillard's Exclusive") and colors. A search that names a category opens that category, whose products are returned. A search with no match returns an empty list. Prices are those of the US store.

### How do I automatically search Dillard's products on dillards.com?

Ask an AI agent connected to Reduck to run reduck/dillards.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products

### Is there a dillards.com API to search Dillard's products?

You do not need one. "Search Dillard's products" drives the real dillards.com pages in a browser, so it works whether or not dillards.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency, page_count, has_next_page.

### Do I need to be logged in to dillards.com?

No. It only uses pages of dillards.com that are reachable without signing in.

### Does it change anything on dillards.com, or only read data?

It only reads. It looks things up on dillards.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dillards.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dillards.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dillards.com/search-products
