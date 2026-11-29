# Search Wayfair products

Automatically search Wayfair products on wayfair.com. Search Wayfair.com by free-text query and return one page of results: each product's listing id, name, brand, url, price, previous price, currency, rating, review count, image, deal badge and whether it is sponsored, plus the number of result pages. Wayfair often answers a query with a category page (a search for "office chair" opens Office Chairs): the url it landed on is returned. A page past the last one returns no items. Prices are in USD for the US site. Run it from a US browser (managed, region us-east-1).

- Site: wayfair.com
- Address: `reduck/wayfair.com/search-products`
- Updated: 2026-11-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/wayfair.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/wayfair.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page (1-based).

## Output

- `url` (string, required): The page Wayfair showed, often a category page the query redirects to.
- `page` (integer, required)
- `count` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer | null, required): Number of result pages Wayfair lists for the query. A page past it returns no items.

## FAQ

### What does "Search Wayfair products" do?

Search Wayfair.com by free-text query and return one page of results: each product's listing id, name, brand, url, price, previous price, currency, rating, review count, image, deal badge and whether it is sponsored, plus the number of result pages. Wayfair often answers a query with a category page (a search for "office chair" opens Office Chairs): the url it landed on is returned. A page past the last one returns no items. Prices are in USD for the US site. Run it from a US browser (managed, region us-east-1).

### How do I automatically search Wayfair products on wayfair.com?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/search-products

### Is there a wayfair.com API to search Wayfair products?

You do not need one. "Search Wayfair products" drives the real wayfair.com pages in a browser, so it works whether or not wayfair.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, count, items, query, total_pages.

### Do I need to be logged in to wayfair.com?

No. It only uses pages of wayfair.com that are reachable without signing in.

### Does it change anything on wayfair.com, or only read data?

It only reads. It looks things up on wayfair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/wayfair.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/wayfair.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/wayfair.com/search-products
