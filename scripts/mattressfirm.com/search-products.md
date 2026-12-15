# Search Mattress Firm products

Automatically search Mattress Firm products on mattressfirm.com. Search mattressfirm.com by free text, with the filters of its results page (size, sleep position, comfort, type, brand, price and the others it lists in facets). Returns the total count, the facets with their values and counts, and the products: url, id, variant id, name, brand, price and the price before a discount in USD, picture, delivery line, rating, review count, badges, promotion line, comfort and the sleepers it is best for. Like the site's own list, page N holds every result from the first up to page N (about 14 a page); has_next_page says when more remain. A search with no match returns an empty list.

- Site: mattressfirm.com
- Address: `reduck/mattressfirm.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mattressfirm.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): How many pages of results to load, as the site's list does: page 2 returns results 1 to about 28.
- `filters` (object, optional): Filters of the results page, as facet name to value, both from facets of an earlier call, e.g. {"size": "King", "comfort": "Medium"}.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `facets` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `headline` (string | null, optional)

## FAQ

### What does "Search Mattress Firm products" do?

Search mattressfirm.com by free text, with the filters of its results page (size, sleep position, comfort, type, brand, price and the others it lists in facets). Returns the total count, the facets with their values and counts, and the products: url, id, variant id, name, brand, price and the price before a discount in USD, picture, delivery line, rating, review count, badges, promotion line, comfort and the sleepers it is best for. Like the site's own list, page N holds every result from the first up to page N (about 14 a page); has_next_page says when more remain. A search with no match returns an empty list.

### How do I automatically search Mattress Firm products on mattressfirm.com?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/search-products

### Is there a mattressfirm.com API to search Mattress Firm products?

You do not need one. "Search Mattress Firm products" drives the real mattressfirm.com pages in a browser, so it works whether or not mattressfirm.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, filters.

### What does it return?

It returns url, page, items, query, facets, currency, headline, has_next_page, total_results.

### Do I need to be logged in to mattressfirm.com?

No. It only uses pages of mattressfirm.com that are reachable without signing in.

### Does it change anything on mattressfirm.com, or only read data?

It only reads. It looks things up on mattressfirm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mattressfirm.com/search-products
