# Search CSL-Computer products

Automatically search CSL-Computer products on csl-computer.com. Search the CSL-Computer shop (PCs, notebooks, mini PCs, accessories) and return the products of the results page with price, struck-through price, stock line, rating and pictures. Prices in EUR for Germany.

- Site: csl-computer.com
- Address: `reduck/csl-computer.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csl-computer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "rtx 5070".
- `page` (integer, optional): Results page (48 products a page).
- `limit` (integer, optional): Most products to return from the page.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `message` (string, optional): The page's words when the search has no result.
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search CSL-Computer products" do?

Search the CSL-Computer shop (PCs, notebooks, mini PCs, accessories) and return the products of the results page with price, struck-through price, stock line, rating and pictures. Prices in EUR for Germany.

### How do I automatically search CSL-Computer products on csl-computer.com?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/search-products

### Is there a csl-computer.com API to search CSL-Computer products?

You do not need one. "Search CSL-Computer products" drives the real csl-computer.com pages in a browser, so it works whether or not csl-computer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit.

### What does it return?

It returns page, items, query, message, currency, has_next_page.

### Do I need to be logged in to csl-computer.com?

No. It only uses pages of csl-computer.com that are reachable without signing in.

### Does it change anything on csl-computer.com, or only read data?

It only reads. It looks things up on csl-computer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csl-computer.com/search-products
