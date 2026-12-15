# Search Bulk products

Automatically search Bulk products on bulk.com. Search Bulk's UK store (bulk.com/uk) by free text, with its sort (relevance, price low to high, price high to low) and its filters (flavour, size, suitable for, goal, protein per shake, protein type, product type), whose values the facets of an earlier search give. Returns one page of 20 results: each product's name and variant subtitle, URL, SKU, price and price before the discount in pounds, picture, rating and review count, badge and sale text, with the total count and whether a next page exists. A search with no match returns an empty list.

- Site: bulk.com
- Address: `reduck/bulk.com/search-products`
- Updated: 2026-12-14 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bulk.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bulk.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "whey".
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant), price-asc (Price - Low to High), price-desc (Price - High to Low).
- `filters` (array, optional): Filters as facet:value, taken from facets of an earlier search, e.g. "bp_flavour_label:Vanilla" or "bp_size_label:1kg". Values of one facet are alternatives; different facets all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `currency` (string, required): ISO 4217 code of every price: GBP on the UK store.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Bulk products" do?

Search Bulk's UK store (bulk.com/uk) by free text, with its sort (relevance, price low to high, price high to low) and its filters (flavour, size, suitable for, goal, protein per shake, protein type, product type), whose values the facets of an earlier search give. Returns one page of 20 results: each product's name and variant subtitle, URL, SKU, price and price before the discount in pounds, picture, rating and review count, badge and sale text, with the total count and whether a next page exists. A search with no match returns an empty list.

### How do I automatically search Bulk products on bulk.com?

Ask an AI agent connected to Reduck to run reduck/bulk.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/search-products

### Is there a bulk.com API to search Bulk products?

You do not need one. "Search Bulk products" drives the real bulk.com pages in a browser, so it works whether or not bulk.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, query, facets, currency, has_next_page, total_results.

### Do I need to be logged in to bulk.com?

No. It only uses pages of bulk.com that are reachable without signing in.

### Does it change anything on bulk.com, or only read data?

It only reads. It looks things up on bulk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bulk.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bulk.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bulk.com/search-products
