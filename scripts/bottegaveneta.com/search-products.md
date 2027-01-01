# Search Bottega Veneta Japan products

Automatically search Bottega Veneta Japan products on bottegaveneta.com. Searches the Japanese store of Bottega Veneta (bottegaveneta.com/ja-jp) and returns the products of one results page, in yen, tax included: name, price, pictures, badges such as new or out of stock, colours, and the total result count. Page with start. A search with no match returns an empty list.

- Site: bottegaveneta.com
- Address: `reduck/bottegaveneta.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bottegaveneta.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/search-products
```

## Input

- `query` (string, required): What to search for, in Japanese or English.
- `limit` (integer, optional): How many products to return, as the site's page size.
- `start` (integer, optional): Offset of the first product, for paging: 0, then 24, 48…

## Output

- `items` (array, required)
- `query` (string, optional)
- `start` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bottega Veneta Japan products" do?

Searches the Japanese store of Bottega Veneta (bottegaveneta.com/ja-jp) and returns the products of one results page, in yen, tax included: name, price, pictures, badges such as new or out of stock, colours, and the total result count. Page with start. A search with no match returns an empty list.

### How do I automatically search Bottega Veneta Japan products on bottegaveneta.com?

Ask an AI agent connected to Reduck to run reduck/bottegaveneta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/search-products

### Is there a bottegaveneta.com API to search Bottega Veneta Japan products?

You do not need one. "Search Bottega Veneta Japan products" drives the real bottegaveneta.com pages in a browser, so it works whether or not bottegaveneta.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, start.

### What does it return?

It returns items, query, start, currency, total_results.

### Do I need to be logged in to bottegaveneta.com?

No. It only uses pages of bottegaveneta.com that are reachable without signing in.

### Does it change anything on bottegaveneta.com, or only read data?

It only reads. It looks things up on bottegaveneta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bottegaveneta.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bottegaveneta.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bottegaveneta.com/search-products
