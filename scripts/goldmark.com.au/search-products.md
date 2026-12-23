# Search Goldmark products

Automatically search Goldmark products on goldmark.com.au. Search goldmark.com.au (Australia), one page of 24 products at a time: each product's item number, link, name, price and price before a discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, colour, size and pictures. Optional: a sort and filters (category, gender, gemstone, colour, material, price…) by the ids that sorts and filters return. Returns the total count, the sorts and the filters of this search. An empty list when Goldmark finds nothing. A search that Goldmark answers with one product's page returns that product.

- Site: goldmark.com.au
- Address: `reduck/goldmark.com.au/search-products`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goldmark.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional): The page of results, 24 per page.
- `sort` (string, optional): A sort by its id from sorts (relevance:desc, price:asc, price:desc, newest:desc, popular:desc, sale:desc). Omit for the page's default.
- `filters` (array, optional): Filters as field:value, from filters of an earlier run (gender:Ladies, material:9ct Yellow Gold, price:0:50).

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer | null, optional)
- `query` (string, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)
- `items_per_page` (integer | null, optional)

## FAQ

### What does "Search Goldmark products" do?

Search goldmark.com.au (Australia), one page of 24 products at a time: each product's item number, link, name, price and price before a discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, colour, size and pictures. Optional: a sort and filters (category, gender, gemstone, colour, material, price…) by the ids that sorts and filters return. Returns the total count, the sorts and the filters of this search. An empty list when Goldmark finds nothing. A search that Goldmark answers with one product's page returns that product.

### How do I automatically search Goldmark products on goldmark.com.au?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/search-products

### Is there a goldmark.com.au API to search Goldmark products?

You do not need one. "Search Goldmark products" drives the real goldmark.com.au pages in a browser, so it works whether or not goldmark.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, total_results, items_per_page.

### Do I need to be logged in to goldmark.com.au?

No. It only uses pages of goldmark.com.au that are reachable without signing in.

### Does it change anything on goldmark.com.au, or only read data?

It only reads. It looks things up on goldmark.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goldmark.com.au/search-products
