# Search celio.com products

Automatically search celio.com products on celio.com. Search the products of celio.com (France), as its search page lists them: name, URL, id, price and price before a discount in euros, pictures, rating and review count, colours, sizes with their stock, category and badge. Optional filters the page offers: colour group, size and a price range, by the values that filters returns; paging by page and limit. An empty list when celio.com has no match.

- Site: celio.com
- Address: `reduck/celio.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/celio.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/celio.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in celio.com's search box.
- `page` (integer, optional): The page of results, from 0.
- `limit` (integer, optional): Products per page (the site shows 32).
- `sizes` (array, optional): Sizes, by their value in filters.sizes (for example "M", "42").
- `colors` (array, optional): Colour groups, by their value in filters.colors of an earlier call (for example "Noir;#2a2927").
- `maxPrice` (number, optional): Highest price, in euros.
- `minPrice` (number, optional): Lowest price, in euros.

## Output

- `page` (integer, required)
- `items` (array, required)
- `pages` (integer, required)
- `total` (integer, required)
- `query` (string, optional)
- `filters` (object, optional)
- `currency` (string, optional)

## FAQ

### What does "Search celio.com products" do?

Search the products of celio.com (France), as its search page lists them: name, URL, id, price and price before a discount in euros, pictures, rating and review count, colours, sizes with their stock, category and badge. Optional filters the page offers: colour group, size and a price range, by the values that filters returns; paging by page and limit. An empty list when celio.com has no match.

### How do I automatically search celio.com products on celio.com?

Ask an AI agent connected to Reduck to run reduck/celio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/search-products

### Is there a celio.com API to search celio.com products?

You do not need one. "Search celio.com products" drives the real celio.com pages in a browser, so it works whether or not celio.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, sizes, colors, maxPrice, minPrice.

### What does it return?

It returns page, items, pages, query, total, filters, currency.

### Do I need to be logged in to celio.com?

No. It only uses pages of celio.com that are reachable without signing in.

### Does it change anything on celio.com, or only read data?

It only reads. It looks things up on celio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/celio.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/celio.com/search-products
