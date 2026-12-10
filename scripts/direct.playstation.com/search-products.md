# Search PlayStation Direct products

Automatically search PlayStation Direct products on direct.playstation.com. Searches PlayStation Direct (direct.playstation.com, Sony's US store for consoles, accessories, games and merchandise) by free text, with the sort orders of its search page, one page of 20 results at a time. Returns the total number of results and pages, has_next_page, and for each product its code, name, link, picture, price and the regular price before a deal in USD, the deal's badge and dates, stock status, whether it is a pre-order, and its release date. The store has no filters on its search page. A search with no match returns no items.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example dualsense.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the search page: onlineDate-desc (Most Recent, the page's default), name-asc, name-desc, price-asc (low to high), price-desc (high to low).

## Output

- `url` (string, required): The search page.
- `page` (integer, required)
- `sort` (string, required): The sort the store applied.
- `items` (array, required): The results in page order.
- `query` (string, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required): True when the store offers a page after this one.
- `total_results` (integer, required)

## FAQ

### What does "Search PlayStation Direct products" do?

Searches PlayStation Direct (direct.playstation.com, Sony's US store for consoles, accessories, games and merchandise) by free text, with the sort orders of its search page, one page of 20 results at a time. Returns the total number of results and pages, has_next_page, and for each product its code, name, link, picture, price and the regular price before a deal in USD, the deal's badge and dates, stock status, whether it is a pre-order, and its release date. The store has no filters on its search page. A search with no match returns no items.

### How do I automatically search PlayStation Direct products on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products

### Is there a direct.playstation.com API to search PlayStation Direct products?

You do not need one. "Search PlayStation Direct products" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/search-products
