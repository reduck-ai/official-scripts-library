# Search Canadian Tire products

Automatically search Canadian Tire products on canadiantire.ca. Search canadiantire.ca by free-text query, with the site's sort and its page of results (up to 100 a page). Returns query, page, url, the store the prices and stock are shown for (the store nearest the browser), result_count, has_next_page, the sorts the site offers, currency (CAD) and items: id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, images, rating, review_count, availability (the store stock line, "12 In Stock" or "Only 5 left"), store_quantity, badges and sku_number. A search with no match returns an empty list. When the site answers a search with another page (a product or a category), the run fails with an error that gives that page. When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

- Site: canadiantire.ca
- Address: `reduck/canadiantire.ca/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadiantire.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 1 first. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), topdeals desc, bestseller desc, price desc, price asc, ratings desc, newarrival desc.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `sorts` (array, optional)
- `store_id` (string | null, optional): The store whose prices and stock the results show.
- `result_count` (number | null, optional)

## FAQ

### What does "Search Canadian Tire products" do?

Search canadiantire.ca by free-text query, with the site's sort and its page of results (up to 100 a page). Returns query, page, url, the store the prices and stock are shown for (the store nearest the browser), result_count, has_next_page, the sorts the site offers, currency (CAD) and items: id, url, name, brand, price, list_price (the price before a sale), price_message ("Save 41% ($90.00)"), sale_ends, images, rating, review_count, availability (the store stock line, "12 In Stock" or "Only 5 left"), store_quantity, badges and sku_number. A search with no match returns an empty list. When the site answers a search with another page (a product or a category), the run fails with an error that gives that page. When Canadian Tire refuses this browser, the run fails with cause "blocked": run it again on another browser, from Canada.

### How do I automatically search Canadian Tire products on canadiantire.ca?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/search-products

### Is there a canadiantire.ca API to search Canadian Tire products?

You do not need one. "Search Canadian Tire products" drives the real canadiantire.ca pages in a browser, so it works whether or not canadiantire.ca offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, sorts, currency, store_id, result_count, has_next_page.

### Do I need to be logged in to canadiantire.ca?

No. It only uses pages of canadiantire.ca that are reachable without signing in.

### Does it change anything on canadiantire.ca, or only read data?

It only reads. It looks things up on canadiantire.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadiantire.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadiantire.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadiantire.ca/search-products
