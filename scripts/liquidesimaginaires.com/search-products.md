# Search Liquides Imaginaires products

Automatically search Liquides Imaginaires products on liquidesimaginaires.com. Search the perfumes, sets and accessories of Liquides Imaginaires (US store, prices in US dollars) by free text. Returns one page of 12 results as the search page shows them: name, URL and handle (which Get Liquides Imaginaires product takes), the price of the size the card selects, the price before a discount when one is shown, picture, olfactory family, badges such as Best seller, sizes with their prices, and whether it can be bought. The search page offers no filter and no sort, and it matches loosely: a query that matches nothing still lists close products. Pass next_cursor back as cursor for the next page; it is null on the last page. The site shows no rating and no delivery line on its results.

- Site: liquidesimaginaires.com
- Address: `reduck/liquidesimaginaires.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/liquidesimaginaires.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "blanche" or "rose".
- `cursor` (string, optional): next_cursor of the previous page. Omit for the first page.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `next_cursor` (string | null, required)
- `total_count` (integer | null, required): The count the page states ("30 creations found").

## FAQ

### What does "Search Liquides Imaginaires products" do?

Search the perfumes, sets and accessories of Liquides Imaginaires (US store, prices in US dollars) by free text. Returns one page of 12 results as the search page shows them: name, URL and handle (which Get Liquides Imaginaires product takes), the price of the size the card selects, the price before a discount when one is shown, picture, olfactory family, badges such as Best seller, sizes with their prices, and whether it can be bought. The search page offers no filter and no sort, and it matches loosely: a query that matches nothing still lists close products. Pass next_cursor back as cursor for the next page; it is null on the last page. The site shows no rating and no delivery line on its results.

### How do I automatically search Liquides Imaginaires products on liquidesimaginaires.com?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/search-products

### Is there a liquidesimaginaires.com API to search Liquides Imaginaires products?

You do not need one. "Search Liquides Imaginaires products" drives the real liquidesimaginaires.com pages in a browser, so it works whether or not liquidesimaginaires.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor.

### What does it return?

It returns url, items, query, currency, next_cursor, total_count.

### Do I need to be logged in to liquidesimaginaires.com?

No. It only uses pages of liquidesimaginaires.com that are reachable without signing in.

### Does it change anything on liquidesimaginaires.com, or only read data?

It only reads. It looks things up on liquidesimaginaires.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/liquidesimaginaires.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/liquidesimaginaires.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/liquidesimaginaires.com/search-products
