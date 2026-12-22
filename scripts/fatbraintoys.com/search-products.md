# Search Fat Brain Toys products

Automatically search Fat Brain Toys products on fatbraintoys.com. Search the Fat Brain Toys (US) store by free-text query, with its sort order and price range. Returns one page of up to 50 results: query, page, url, currency, total_results, has_next_page and items (sku, url, name, price, price text, discount label such as "20% off!", rating, review count, images). A search card shows no stock or delivery line: those fields are null, and get-product gives them. An empty list means the store found no match.

- Site: fatbraintoys.com
- Address: `reduck/fatbraintoys.com/search-products`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fatbraintoys.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 50 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: popularity (the store's default), price-asc (low to high), price-desc (high to low).
- `price_max` (number, optional): Maximum price in US dollars.
- `price_min` (number, optional): Minimum price in US dollars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): USD: the store sells in US dollars.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of results the page states. Null when it states none.

## FAQ

### What does "Search Fat Brain Toys products" do?

Search the Fat Brain Toys (US) store by free-text query, with its sort order and price range. Returns one page of up to 50 results: query, page, url, currency, total_results, has_next_page and items (sku, url, name, price, price text, discount label such as "20% off!", rating, review count, images). A search card shows no stock or delivery line: those fields are null, and get-product gives them. An empty list means the store found no match.

### How do I automatically search Fat Brain Toys products on fatbraintoys.com?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/search-products

### Is there a fatbraintoys.com API to search Fat Brain Toys products?

You do not need one. "Search Fat Brain Toys products" drives the real fatbraintoys.com pages in a browser, so it works whether or not fatbraintoys.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to fatbraintoys.com?

No. It only uses pages of fatbraintoys.com that are reachable without signing in.

### Does it change anything on fatbraintoys.com, or only read data?

It only reads. It looks things up on fatbraintoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fatbraintoys.com/search-products
