# Search Crate & Barrel products

Automatically search Crate & Barrel products on crateandbarrel.com. Search the Crate & Barrel US catalogue and get products with prices, ratings and color options.

- Site: crateandbarrel.com
- Address: `reduck/crateandbarrel.com/search-products`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Use it to find and compare furniture and home products on crateandbarrel.com. You get one page of 100 products in the site's order, with price, regular price, rating, review count, image and color options. You also get the total number of results. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crateandbarrel.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the site's search box (for example "table lamp"), or a product id.
- `page` (integer, optional): Page of results, 100 products a page.
- `sort` (string, optional): Order of the results, as the site's sort menu offers it.
- `zipCode` (string, optional): A US ZIP code to deliver to, for example 10001. Omit for the ZIP the site picks from the browser's address.

## Output

- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: USD.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Number of products the site finds for the query.

## FAQ

### What does "Search Crate & Barrel products" do?

Search the Crate & Barrel catalogue (crateandbarrel.com, US) for a query and return one page of products (100 a page), in the site's order or a sort of its menu: id, name, link, price, regular price, price label (Sale, Clearance), promo code, the lines the site puts on each (Bestseller, Lowest Price of the Year!), pictures, rating, review count, free shipping, final sale, stock codes, brand, category and colors, with the total number of results. Optional: a US ZIP code to deliver to.

### How do I automatically search Crate & Barrel products on crateandbarrel.com?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/search-products

### Is there a crateandbarrel.com API to search Crate & Barrel products?

You do not need one. "Search Crate & Barrel products" drives the real crateandbarrel.com pages in a browser, so it works whether or not crateandbarrel.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns page, sort, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to crateandbarrel.com?

No. It only uses pages of crateandbarrel.com that are reachable without signing in.

### Does it change anything on crateandbarrel.com, or only read data?

It only reads. It looks things up on crateandbarrel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crateandbarrel.com/search-products
