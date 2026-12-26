# Search Adlibris products

Automatically search Adlibris products on adlibris.com. Search Adlibris Sweden (books, yarn, games, puzzles) and get one page of 24 results: each product's URL, id, EAN, name, authors or brand, format, price in SEK, regular price when reduced, badges (series part, discount), stock line, picture, rating and review count, with the total number of matches. Pass page for the next pages. A search with no match returns an empty list.

- Site: adlibris.com
- Address: `reduck/adlibris.com/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adlibris.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adlibris.com/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results, 24 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `total` (integer, required)
- `total_pages` (integer, required)
- `query` (string, optional)
- `currency` (string, optional)

## FAQ

### What does "Search Adlibris products" do?

Search Adlibris Sweden (books, yarn, games, puzzles) and get one page of 24 results: each product's URL, id, EAN, name, authors or brand, format, price in SEK, regular price when reduced, badges (series part, discount), stock line, picture, rating and review count, with the total number of matches. Pass page for the next pages. A search with no match returns an empty list.

### How do I automatically search Adlibris products on adlibris.com?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/search-products

### Is there a adlibris.com API to search Adlibris products?

You do not need one. "Search Adlibris products" drives the real adlibris.com pages in a browser, so it works whether or not adlibris.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total, currency, total_pages.

### Do I need to be logged in to adlibris.com?

No. It only uses pages of adlibris.com that are reachable without signing in.

### Does it change anything on adlibris.com, or only read data?

It only reads. It looks things up on adlibris.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adlibris.com/search-products
