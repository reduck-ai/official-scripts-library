# Search 1stDibs products

Automatically search 1stDibs products on 1stdibs.com. Search 1stDibs (antiques, design, art, jewelry, fashion) for a query, one page of about 60 items at a time. Each item gives its id, URL, name, price as the grid shows it in US dollars, the sale label and discount ("20% Off") when it is on sale, its picture, Free Shipping when the tile says so, whether it is a sponsored listing, and the tile's other badges ("In 1 Cart"). Returns the result count. A query with no match returns an empty list. 1stDibs can answer a query with a category page: the items are then that page's.

- Site: 1stdibs.com
- Address: `reduck/1stdibs.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/1stdibs.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the search box.
- `page` (integer, optional): Results page, from 1.

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search 1stDibs products" do?

Search 1stDibs (antiques, design, art, jewelry, fashion) for a query, one page of about 60 items at a time. Each item gives its id, URL, name, price as the grid shows it in US dollars, the sale label and discount ("20% Off") when it is on sale, its picture, Free Shipping when the tile says so, whether it is a sponsored listing, and the tile's other badges ("In 1 Cart"). Returns the result count. A query with no match returns an empty list. 1stDibs can answer a query with a category page: the items are then that page's.

### How do I automatically search 1stDibs products on 1stdibs.com?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/search-products

### Is there a 1stdibs.com API to search 1stDibs products?

You do not need one. "Search 1stDibs products" drives the real 1stdibs.com pages in a browser, so it works whether or not 1stdibs.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, items, currency, total_results.

### Do I need to be logged in to 1stdibs.com?

No. It only uses pages of 1stdibs.com that are reachable without signing in.

### Does it change anything on 1stdibs.com, or only read data?

It only reads. It looks things up on 1stdibs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/1stdibs.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/1stdibs.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/1stdibs.com/search-products
