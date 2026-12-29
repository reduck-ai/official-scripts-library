# Search Agata Meble products

Automatically search Agata Meble products on agatameble.pl. Search the products of agatameble.pl (Agata, Polish furniture and home shop), 40 a page in the site's default order, with price in PLN, price before a discount, lowest price of the last 30 days, badges, shipping time, stock and rating. An empty list when the site finds nothing.

- Site: agatameble.pl
- Address: `reduck/agatameble.pl/search-products`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agatameble.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box ("sofa").
- `page` (integer, optional): The page of results, 40 products a page.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string | null, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Agata Meble products" do?

Search the products of agatameble.pl (Agata, Polish furniture and home shop), 40 a page in the site's default order, with price in PLN, price before a discount, lowest price of the last 30 days, badges, shipping time, stock and rating. An empty list when the site finds nothing.

### How do I automatically search Agata Meble products on agatameble.pl?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/search-products

### Is there a agatameble.pl API to search Agata Meble products?

You do not need one. "Search Agata Meble products" drives the real agatameble.pl pages in a browser, so it works whether or not agatameble.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, total_pages, total_results.

### Do I need to be logged in to agatameble.pl?

No. It only uses pages of agatameble.pl that are reachable without signing in.

### Does it change anything on agatameble.pl, or only read data?

It only reads. It looks things up on agatameble.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agatameble.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agatameble.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agatameble.pl/search-products
