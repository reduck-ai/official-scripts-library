# Search JD Sports Italia products

Automatically search JD Sports Italia products on jdsports.it. Search products on JD Sports Italia (jdsports.it) by keywords, and get one page of results in the order the site recommends: each product with its JD Sports product id, name, brand, colour, link, image, price and earlier price in euros, discount, badge, sizes and whether it is in stock. A page has up to 72 results: pass page for the next ones, and use pageCount to know how many there are. A search with no match gives an empty list. When the site opens a brand or category page for the words, redirectUrl gives that page.

- Site: jdsports.it
- Address: `reduck/jdsports.it/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jdsports.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jdsports.it/search-products
```

## Input

- `query` (string, required): Search words, as typed in the JD Sports search box.
- `page` (integer, optional): The result page, from 1. JD Sports shows up to 72 results on a page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, optional): The number of products the site counts for the search.
- `currency` (string | null, optional)
- `pageSize` (integer | null, optional)
- `pageCount` (integer | null, optional)
- `redirectUrl` (string | null, optional): The page the site opened instead of a search, when it sent the words to a brand or category page.

## FAQ

### What does "Search JD Sports Italia products" do?

Search products on JD Sports Italia (jdsports.it) by keywords, and get one page of results in the order the site recommends: each product with its JD Sports product id, name, brand, colour, link, image, price and earlier price in euros, discount, badge, sizes and whether it is in stock. A page has up to 72 results: pass page for the next ones, and use pageCount to know how many there are. A search with no match gives an empty list. When the site opens a brand or category page for the words, redirectUrl gives that page.

### How do I automatically search JD Sports Italia products on jdsports.it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/search-products

### Is there a jdsports.it API to search JD Sports Italia products?

You do not need one. "Search JD Sports Italia products" drives the real jdsports.it pages in a browser, so it works whether or not jdsports.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, total, currency, pageSize, pageCount, redirectUrl.

### Do I need to be logged in to jdsports.it?

No. It only uses pages of jdsports.it that are reachable without signing in.

### Does it change anything on jdsports.it, or only read data?

It only reads. It looks things up on jdsports.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jdsports.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jdsports.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jdsports.it/search-products
