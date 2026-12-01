# Search Amazfit products

Automatically search Amazfit products on amazfit.com. Search the Amazfit US store (us.amazfit.com) by keywords, 24 products a page, in the store's own order: for each product its handle (pass it to Get Amazfit product or Add to Amazfit cart), title, type, link, price and struck-through price in US dollars, whether it is available, its number of variants and its image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

- Site: amazfit.com
- Address: `reduck/amazfit.com/search-products`
- Updated: 2026-11-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazfit.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazfit.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "balance" or "t-rex".
- `page` (integer, optional): Page of results, 24 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Amazfit products" do?

Search the Amazfit US store (us.amazfit.com) by keywords, 24 products a page, in the store's own order: for each product its handle (pass it to Get Amazfit product or Add to Amazfit cart), title, type, link, price and struck-through price in US dollars, whether it is available, its number of variants and its image, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Amazfit products on amazfit.com?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/search-products

### Is there a amazfit.com API to search Amazfit products?

You do not need one. "Search Amazfit products" drives the real amazfit.com pages in a browser, so it works whether or not amazfit.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to amazfit.com?

No. It only uses pages of amazfit.com that are reachable without signing in.

### Does it change anything on amazfit.com, or only read data?

It only reads. It looks things up on amazfit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazfit.com/search-products
