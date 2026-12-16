# Search Sport Chek products

Automatically search Sport Chek products on sportchek.ca. Search Sport Chek Canada by keywords and get one page of products with brand, rating and link.

- Site: sportchek.ca
- Address: `reduck/sportchek.ca/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find sports products on sportchek.ca. You get each product's code, name, link, brand, rating, review count and image, plus the total number of results. The search gives no prices: use the Get Sport Chek product script for them. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sportchek.ca/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/search-products
```

## Input

- `page` (integer, required): Result page, 1 for the first.
- `query` (string, required): Keywords, e.g. running shoes.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `total_pages` (integer, optional)
- `corrected_query` (string | null, optional)

## FAQ

### What does "Search Sport Chek products" do?

Search Sport Chek (sportchek.ca, Canada) by keywords, one page at a time in the store's own order: for each product its code (pass it to Get Sport Chek product), name, link, brand, rating, review count, badges, image and number of variants, plus the total number of results, the page count and the corrected query when the site corrects it. Prices are per variant: Get Sport Chek product gives them. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Sport Chek products on sportchek.ca?

Ask an AI agent connected to Reduck to run reduck/sportchek.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/search-products

### Is there a sportchek.ca API to search Sport Chek products?

You do not need one. "Search Sport Chek products" drives the real sportchek.ca pages in a browser, so it works whether or not sportchek.ca offers an API for this.

### What information do I need to provide?

Required: query, page.

### What does it return?

It returns page, items, query, total_pages, has_next_page, total_results, corrected_query.

### Do I need to be logged in to sportchek.ca?

No. It only uses pages of sportchek.ca that are reachable without signing in.

### Does it change anything on sportchek.ca, or only read data?

It only reads. It looks things up on sportchek.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sportchek.ca/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sportchek.ca/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sportchek.ca/search-products
