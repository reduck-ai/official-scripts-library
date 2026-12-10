# Search Beats by Dre US products

Automatically search Beats by Dre US products on beatsbydre.com. Search Beats by Dre's US site (www.beatsbydre.com) by free-text query, as its search panel does (its Explore tab). Returns the number of results the site counts, the page (30 per page) and its results in order, each with title, description, category (e.g. Products), URL and picture. The site's search lists product pages and other pages without prices: get prices from the product pages. Nothing found: items empty and total 0.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "studio".
- `page` (integer, optional): Result page (30 per page). has_next_page says when to stop.
- `limit` (integer, optional): Maximum number of results to return from the page. Default: all of them.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): Results the site counts.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Beats by Dre US products" do?

Search Beats by Dre's US site (www.beatsbydre.com) by free-text query, as its search panel does (its Explore tab). Returns the number of results the site counts, the page (30 per page) and its results in order, each with title, description, category (e.g. Products), URL and picture. The site's search lists product pages and other pages without prices: get prices from the product pages. Nothing found: items empty and total 0.

### How do I automatically search Beats by Dre US products on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products

### Is there a beatsbydre.com API to search Beats by Dre US products?

You do not need one. "Search Beats by Dre US products" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit.

### What does it return?

It returns page, items, query, total, has_next_page.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/search-products
