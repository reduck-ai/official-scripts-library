# Search REI products

Automatically search REI products on rei.com. Search rei.com (REI Co-op, US) by keywords, with REI's sort orders and page sizes. Returns one page of results: query, page, total_results, total_pages, has_next_page, currency (USD) and items, each with its id, url, brand, name, price, list price and savings when reduced, rating, review count, pictures, colours, badges and whether it is an REI Outlet item. REI also shows a few best matches when no product fits the words, so check total_results. A search tile shows no stock or delivery line, so availability, shipping_price and delivery are null.

- Site: rei.com
- Address: `reduck/rei.com/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/rei.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/rei.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in REI's search box.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Best Match), title (Brand A-Z), title_r (Brand Z-A), min-price (Price low to high), max-price (Price high to low), days-old (Newest), rating|num-reviews (Customer Rating), sc_revenue (Bestselling), percentageoff (% Off).
- `page_size` (integer, optional): Results per page, as REI's View 30 / 90 switch.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search REI products" do?

Search rei.com (REI Co-op, US) by keywords, with REI's sort orders and page sizes. Returns one page of results: query, page, total_results, total_pages, has_next_page, currency (USD) and items, each with its id, url, brand, name, price, list price and savings when reduced, rating, review count, pictures, colours, badges and whether it is an REI Outlet item. REI also shows a few best matches when no product fits the words, so check total_results. A search tile shows no stock or delivery line, so availability, shipping_price and delivery are null.

### How do I automatically search REI products on rei.com?

Ask an AI agent connected to Reduck to run reduck/rei.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rei.com/search-products

### Is there a rei.com API to search REI products?

You do not need one. "Search REI products" drives the real rei.com pages in a browser, so it works whether or not rei.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, page_size.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to rei.com?

No. It only uses pages of rei.com that are reachable without signing in.

### Does it change anything on rei.com, or only read data?

It only reads. It looks things up on rei.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/rei.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rei.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/rei.com/search-products
