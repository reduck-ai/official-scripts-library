# Search Provantage products

Automatically search Provantage products on provantage.com. Search the Provantage catalog (in-stock products, as the site shows by default) by keywords or part number, 30 results a page. Returns each main catalog match's SKU, title, URL, image, brand, manufacturer part number, category, price, struck-through price before a discount, Save % badge, offer label and stock, and whether a next page exists. A query with no match returns an empty items list.

- Site: provantage.com
- Address: `reduck/provantage.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/search-products
```

## Input

- `query` (string, required): Keywords or a part number, e.g. usb c dock.
- `page` (integer, optional): Results page, 1 for the first.

## Output

- `url` (string, required): The results page read.
- `page` (integer, required): Page number read.
- `items` (array, required): The main catalog matches of the page, in page order.
- `query` (string, required): The query searched.
- `has_next_page` (boolean, required): True when the pager links to the next page.

## FAQ

### What does "Search Provantage products" do?

Search the Provantage catalog (in-stock products, as the site shows by default) by keywords or part number, 30 results a page. Returns each main catalog match's SKU, title, URL, image, brand, manufacturer part number, category, price, struck-through price before a discount, Save % badge, offer label and stock, and whether a next page exists. A query with no match returns an empty items list.

### How do I automatically search Provantage products on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/search-products

### Is there a provantage.com API to search Provantage products?

You do not need one. "Search Provantage products" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, has_next_page.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It only reads. It looks things up on provantage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/search-products
