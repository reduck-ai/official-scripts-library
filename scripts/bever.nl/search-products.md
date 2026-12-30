# Search Bever products

Automatically search Bever products on bever.nl. Search the products of bever.nl, the Dutch outdoor shop, by a query: the items of one result page (about 50), each with its price, the price before a discount, colours, sizes, rating and picture, plus the total count and the number of pages. A query that matches a category opens that category, as on the site. An empty list means Bever found nothing.

- Site: bever.nl
- Address: `reduck/bever.nl/search-products`
- Updated: 2026-12-29 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bever.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bever.nl/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional): The result page, from 0.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bever products" do?

Search the products of bever.nl, the Dutch outdoor shop, by a query: the items of one result page (about 50), each with its price, the price before a discount, colours, sizes, rating and picture, plus the total count and the number of pages. A query that matches a category opens that category, as on the site. An empty list means Bever found nothing.

### How do I automatically search Bever products on bever.nl?

Ask an AI agent connected to Reduck to run reduck/bever.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/search-products

### Is there a bever.nl API to search Bever products?

You do not need one. "Search Bever products" drives the real bever.nl pages in a browser, so it works whether or not bever.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, total_pages, total_results.

### Do I need to be logged in to bever.nl?

No. It only uses pages of bever.nl that are reachable without signing in.

### Does it change anything on bever.nl, or only read data?

It only reads. It looks things up on bever.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bever.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bever.nl/search-products
