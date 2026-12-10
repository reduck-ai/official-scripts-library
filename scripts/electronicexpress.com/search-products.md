# Search Electronic Express products

Automatically search Electronic Express products on electronicexpress.com. Search Electronic Express by keyword and read one page of results (24 a page, the site's default) with a page number. Returns the items with their catalog id, URL, brand, title, model, picture, price, the struck-through price and the badge (such as "50% OFF OPEN BOX") when the card shows them, and the rating and review count; plus the total and has_next_page. A search with no match returns no items. The site's sort and its left-column filters are not arguments of this version.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/search-products
```

## Input

- `query` (string, required): Free-text search, such as sony headphones.
- `page` (integer, optional): Result page, from 1 (24 results a page). has_next_page says when to stop.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Electronic Express products" do?

Search Electronic Express by keyword and read one page of results (24 a page, the site's default) with a page number. Returns the items with their catalog id, URL, brand, title, model, picture, price, the struck-through price and the badge (such as "50% OFF OPEN BOX") when the card shows them, and the rating and review count; plus the total and has_next_page. A search with no match returns no items. The site's sort and its left-column filters are not arguments of this version.

### How do I automatically search Electronic Express products on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/search-products

### Is there a electronicexpress.com API to search Electronic Express products?

You do not need one. "Search Electronic Express products" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, has_next_page, total_results.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It only reads. It looks things up on electronicexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/search-products
