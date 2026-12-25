# Search ALDI US products

Automatically search ALDI US products on aldi.us. Search the ALDI US online store (aldi.us) for a free-text query, 40 results a page, at the delivery area and store the site gives this browser (its header names the postal code). Returns the total result count, the postal code used, and for each product its item id, product id, link, name, brand, size, price in US dollars, regular price when on sale, the stock line ("Many in stock"), unit price text and image. A query with no match, or a page past the last, returns an empty list.

- Site: aldi.us
- Address: `reduck/aldi.us/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aldi.us/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aldi.us/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 40 results a page. has_next_page says when to stop.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `postal_code` (string | null, optional)

## FAQ

### What does "Search ALDI US products" do?

Search the ALDI US online store (aldi.us) for a free-text query, 40 results a page, at the delivery area and store the site gives this browser (its header names the postal code). Returns the total result count, the postal code used, and for each product its item id, product id, link, name, brand, size, price in US dollars, regular price when on sale, the stock line ("Many in stock"), unit price text and image. A query with no match, or a page past the last, returns an empty list.

### How do I automatically search ALDI US products on aldi.us?

Ask an AI agent connected to Reduck to run reduck/aldi.us/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/search-products

### Is there a aldi.us API to search ALDI US products?

You do not need one. "Search ALDI US products" drives the real aldi.us pages in a browser, so it works whether or not aldi.us offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, currency, postal_code, has_next_page, total_results.

### Do I need to be logged in to aldi.us?

No. It only uses pages of aldi.us that are reachable without signing in.

### Does it change anything on aldi.us, or only read data?

It only reads. It looks things up on aldi.us and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aldi.us/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aldi.us/search-products
