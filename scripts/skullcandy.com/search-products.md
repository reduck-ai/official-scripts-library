# Search Skullcandy US products

Automatically search Skullcandy US products on skullcandy.com. Search Skullcandy's US store (www.skullcandy.com) by free-text query. Returns one page of results (24 per page, as the store pages them): the number of results the store counts, has_next_page, and the products in page order up to limit, each with name, subtitle, product id, variant id, URL, price and price before the discount in USD, discount label (e.g. "-37%"), badges, colors and picture. The store's search page offers no sort order and no filter. Nothing found, or a page past the last one: items empty and has_next_page false.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "crusher" or "earbuds".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `limit` (integer, optional): Maximum number of products to return from the page. Default: all of them.

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): Products of the page, in page order, up to limit.
- `query` (string, required)
- `total` (integer | null, required): Number of results the store counts. 0 when nothing matches.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Skullcandy US products" do?

Search Skullcandy's US store (www.skullcandy.com) by free-text query. Returns one page of results (24 per page, as the store pages them): the number of results the store counts, has_next_page, and the products in page order up to limit, each with name, subtitle, product id, variant id, URL, price and price before the discount in USD, discount label (e.g. "-37%"), badges, colors and picture. The store's search page offers no sort order and no filter. Nothing found, or a page past the last one: items empty and has_next_page false.

### How do I automatically search Skullcandy US products on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/search-products

### Is there a skullcandy.com API to search Skullcandy US products?

You do not need one. "Search Skullcandy US products" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit.

### What does it return?

It returns url, page, items, query, total, has_next_page.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It only reads. It looks things up on skullcandy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/search-products
