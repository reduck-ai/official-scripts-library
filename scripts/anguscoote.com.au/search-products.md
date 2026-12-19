# Search Angus & Coote products

Automatically search Angus & Coote products on anguscoote.com.au. Search Angus & Coote (anguscoote.com.au, Australia) by free-text query, with the site's sort orders and filters, 24 results a page. Each result gives its id, URL, name, price and the regular price when it is on sale (with their labels as the site writes them, like "Now" and "Reg."), currency, pictures, the badge of the card (for example "Sale") and the sizes it links to. Returns the total count, whether a next page exists, the sort orders and the filters the site offers for this search, with the count of each option. An empty list means the site found nothing. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: anguscoote.com.au
- Address: `reduck/anguscoote.com.au/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anguscoote.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), newest, popular (best seller), price-asc (lowest first), price-desc (highest first), sale (on sale first).
- `filters` (array, optional): Filters as field:value, from filters of an earlier call, for example "gender:Mens" or "filtercategory:Rings".
- `price_max` (number, optional): Maximum price in Australian dollars.
- `price_min` (number, optional): Minimum price in Australian dollars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `sort_options` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Angus & Coote products" do?

Search Angus & Coote (anguscoote.com.au, Australia) by free-text query, with the site's sort orders and filters, 24 results a page. Each result gives its id, URL, name, price and the regular price when it is on sale (with their labels as the site writes them, like "Now" and "Reg."), currency, pictures, the badge of the card (for example "Sale") and the sizes it links to. Returns the total count, whether a next page exists, the sort orders and the filters the site offers for this search, with the count of each option. An empty list means the site found nothing. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Angus & Coote products on anguscoote.com.au?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/search-products

### Is there a anguscoote.com.au API to search Angus & Coote products?

You do not need one. "Search Angus & Coote products" drives the real anguscoote.com.au pages in a browser, so it works whether or not anguscoote.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, sort_options, has_next_page, total_results.

### Do I need to be logged in to anguscoote.com.au?

No. It only uses pages of anguscoote.com.au that are reachable without signing in.

### Does it change anything on anguscoote.com.au, or only read data?

It only reads. It looks things up on anguscoote.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anguscoote.com.au/search-products
