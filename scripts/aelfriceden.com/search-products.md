# Search Aelfric Eden products

Automatically search Aelfric Eden products on aelfriceden.com. Search the Aelfric Eden store (aelfriceden.com) and get one page of products as the site lists them: name, price, struck-through price, discount label, colours, picture and link. Pages hold up to 12 products; pass page for the next ones. The site answers vague queries with its closest matches, so a list is rarely empty. Prices are in US dollars.

- Site: aelfriceden.com
- Address: `reduck/aelfriceden.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aelfriceden.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional)

## Output

- `items` (array, required)
- `page` (integer, optional)
- `currency` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Aelfric Eden products" do?

Search the Aelfric Eden store (aelfriceden.com) and get one page of products as the site lists them: name, price, struck-through price, discount label, colours, picture and link. Pages hold up to 12 products; pass page for the next ones. The site answers vague queries with its closest matches, so a list is rarely empty. Prices are in US dollars.

### How do I automatically search Aelfric Eden products on aelfriceden.com?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/search-products

### Is there a aelfriceden.com API to search Aelfric Eden products?

You do not need one. "Search Aelfric Eden products" drives the real aelfriceden.com pages in a browser, so it works whether or not aelfriceden.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, items, currency, has_next_page, total_results.

### Do I need to be logged in to aelfriceden.com?

No. It only uses pages of aelfriceden.com that are reachable without signing in.

### Does it change anything on aelfriceden.com, or only read data?

It only reads. It looks things up on aelfriceden.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aelfriceden.com/search-products
