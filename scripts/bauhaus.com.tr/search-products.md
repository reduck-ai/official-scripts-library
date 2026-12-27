# Search Bauhaus Türkiye products

Automatically search Bauhaus Türkiye products on bauhaus.com.tr. Searches bauhaus.com.tr (Bauhaus Türkiye) and returns the products of one page of results (24 per page), with price, price before discount, discount, pictures, rating, free shipping and badges, plus the result count the site shows. Sort by newest, lowest or highest price; page through with `page`; `limit` caps the products returned, as on every shop's search. An empty list means the site found no match. Prices are in Turkish lira for delivery in Türkiye: the site has no place picker.

- Site: bauhaus.com.tr
- Address: `reduck/bauhaus.com.tr/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "matkap".
- `page` (integer, optional): Results page, 24 products each.
- `sort` (string, optional): newarrivals (newest, the site's default), priceasc (lowest price first) or pricedesc (highest price first).
- `limit` (integer, optional): Return at most this many products of the page.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bauhaus Türkiye products" do?

Searches bauhaus.com.tr (Bauhaus Türkiye) and returns the products of one page of results (24 per page), with price, price before discount, discount, pictures, rating, free shipping and badges, plus the result count the site shows. Sort by newest, lowest or highest price; page through with `page`; `limit` caps the products returned, as on every shop's search. An empty list means the site found no match. Prices are in Turkish lira for delivery in Türkiye: the site has no place picker.

### How do I automatically search Bauhaus Türkiye products on bauhaus.com.tr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/search-products

### Is there a bauhaus.com.tr API to search Bauhaus Türkiye products?

You do not need one. "Search Bauhaus Türkiye products" drives the real bauhaus.com.tr pages in a browser, so it works whether or not bauhaus.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns page, items, query, currency, total_results.

### Do I need to be logged in to bauhaus.com.tr?

No. It only uses pages of bauhaus.com.tr that are reachable without signing in.

### Does it change anything on bauhaus.com.tr, or only read data?

It only reads. It looks things up on bauhaus.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.com.tr/search-products
