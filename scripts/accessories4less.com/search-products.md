# Search Accessories4less products

Automatically search Accessories4less products on accessories4less.com. Search accessories4less.com, a US home audio shop, by free-text query, with its sort order and pages of 24 results. Returns query, page, url, currency, total_pages, has_next_page and items (id, url, name, brand, price, list_price, discount, condition, sold_out, images and the other product fields). A query that names a brand or a category can open that page instead of results: the items are then the products that page shows. Returns an empty list when the shop finds nothing. The shop takes no delivery place, so the search takes no postcode or country.

- Site: accessories4less.com
- Address: `reduck/accessories4less.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/accessories4less.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevancy (Best Match, the default), store_price.asc (Price Low-High), store_price.desc (Price High-Low), brand.asc (Brand A-Z), brand.desc (Brand Z-A).

## Output

- `url` (string, required): The page the search ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Accessories4less products" do?

Search accessories4less.com, a US home audio shop, by free-text query, with its sort order and pages of 24 results. Returns query, page, url, currency, total_pages, has_next_page and items (id, url, name, brand, price, list_price, discount, condition, sold_out, images and the other product fields). A query that names a brand or a category can open that page instead of results: the items are then the products that page shows. Returns an empty list when the shop finds nothing. The shop takes no delivery place, so the search takes no postcode or country.

### How do I automatically search Accessories4less products on accessories4less.com?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/search-products

### Is there a accessories4less.com API to search Accessories4less products?

You do not need one. "Search Accessories4less products" drives the real accessories4less.com pages in a browser, so it works whether or not accessories4less.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page.

### Do I need to be logged in to accessories4less.com?

No. It only uses pages of accessories4less.com that are reachable without signing in.

### Does it change anything on accessories4less.com, or only read data?

It only reads. It looks things up on accessories4less.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/accessories4less.com/search-products
