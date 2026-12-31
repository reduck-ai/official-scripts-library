# Search Chemist Warehouse NZ products

Automatically search Chemist Warehouse NZ products on chemistwarehouse.co.nz. Search the products of Chemist Warehouse New Zealand by free text, with the sort orders the shop offers and its refine categories. Returns one page of results: each product's id, name, URL, price in New Zealand dollars, the "Why Pay" price when the card shows one, picture, rating, review count, badges (for example "Better than 1/2 price off RRP" or "In Store only") and the delivery line of the page. For some searches, above all brand names, the shop opens a page of its own instead of results: the products of that page are then returned, and opened_page gives its URL. When nothing matches, items is empty. has_next_page says when to stop.

- Site: chemistwarehouse.co.nz
- Address: `reduck/chemistwarehouse.co.nz/search-products`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chemistwarehouse.co.nz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/search-products
```

## Input

- `query` (string, required): Free-text search: a product, a brand, or a product id.
- `page` (integer, optional): Result page, from 1.
- `sort` (string, optional): Sort order: most_popular (the shop's default), price_low (lowest first) or price_high (highest first).
- `limit` (integer, optional): Products per page. The shop shows 48.
- `category` (string, optional): Keep the results of one category, by its id from categories.

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches, or past the last page.
- `query` (string, required)
- `currency` (string, required): The currency of every price.
- `categories` (array, required): The categories that refine these results.
- `opened_page` (string | null, required): The page the shop opens for this search instead of results. Null when it shows results.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Chemist Warehouse NZ products" do?

Search the products of Chemist Warehouse New Zealand by free text, with the sort orders the shop offers and its refine categories. Returns one page of results: each product's id, name, URL, price in New Zealand dollars, the "Why Pay" price when the card shows one, picture, rating, review count, badges (for example "Better than 1/2 price off RRP" or "In Store only") and the delivery line of the page. For some searches, above all brand names, the shop opens a page of its own instead of results: the products of that page are then returned, and opened_page gives its URL. When nothing matches, items is empty. has_next_page says when to stop.

### How do I automatically search Chemist Warehouse NZ products on chemistwarehouse.co.nz?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/search-products

### Is there a chemistwarehouse.co.nz API to search Chemist Warehouse NZ products?

You do not need one. "Search Chemist Warehouse NZ products" drives the real chemistwarehouse.co.nz pages in a browser, so it works whether or not chemistwarehouse.co.nz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, category.

### What does it return?

It returns url, page, items, query, currency, categories, opened_page, has_next_page, total_results.

### Do I need to be logged in to chemistwarehouse.co.nz?

No. It only uses pages of chemistwarehouse.co.nz that are reachable without signing in.

### Does it change anything on chemistwarehouse.co.nz, or only read data?

It only reads. It looks things up on chemistwarehouse.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chemistwarehouse.co.nz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chemistwarehouse.co.nz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chemistwarehouse.co.nz/search-products
