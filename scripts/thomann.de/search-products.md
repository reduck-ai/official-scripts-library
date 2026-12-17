# Search Thomann products

Automatically search Thomann products on thomann.de. Search Thomann musical instruments and get each product's price in euros, availability, stock and rating.

- Site: thomann.de
- Address: `reduck/thomann.de/search-products`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find and compare instruments and music gear. You get 25 products per page, with the total number of results, and B-stock items are flagged. Pass the article number to Get Thomann product or to the Thomann add to cart script. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thomann.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thomann.de/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "gitarrenkabel".
- `page` (integer, optional): Page of results, 25 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_results` (integer, required)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Thomann products" do?

Search Thomann (thomann.de, Germany, musical instruments) products by keywords, 25 a page, in the site's own order: for each product its article number (pass it to Get Thomann product or Add a product to the Thomann cart), name, brand, model, link, price and struck-through price in euros, availability, stock, the most that can be ordered, rating out of 5, review count, image and whether it is a B-stock item, plus the total number of results and whether another page follows. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search Thomann products on thomann.de?

Ask an AI agent connected to Reduck to run reduck/thomann.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/search-products

### Is there a thomann.de API to search Thomann products?

You do not need one. "Search Thomann products" drives the real thomann.de pages in a browser, so it works whether or not thomann.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, has_next_page, total_results.

### Do I need to be logged in to thomann.de?

No. It only uses pages of thomann.de that are reachable without signing in.

### Does it change anything on thomann.de, or only read data?

It only reads. It looks things up on thomann.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thomann.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thomann.de/search-products
