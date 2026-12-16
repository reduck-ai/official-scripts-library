# Search Sony Store Germany products

Automatically search Sony Store Germany products on sony.de. Searches the Sony Store Germany (sony.de/store) by free-text query, with the store's sort orders and filters (facets such as size, colour, price band, category), one page at a time with a page size. Returns the results with code, name, URL, picture, price, price before a discount, rating, stock, delivery, promotions and variants, plus the sorts and the filters the store offers for the query, and the total of results. Some words send the store to a landing page instead of results: then redirect_url names it and items is empty.

- Site: sony.de
- Address: `reduck/sony.de/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sony.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sony.de/search-products
```

## Input

- `query` (string, required): Free-text search query, without a colon (:).
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order, from the output's sorts: relevance (the default), newest, price-asc, price-desc.
- `limit` (integer, optional): Results per page (the store's page size; its own pages show 12).
- `filters` (array, optional): Filters of the store, each as facet:value, from the value of the output's filters for the same query, e.g. "tvScreenSize:tvScreenSize-139cm55in" or "price:200 € - 500 €". Values of one facet are alternatives; different facets all apply.

## Output

- `url` (string, optional)
- `page` (integer, optional)
- `sort` (string, optional)
- `items` (array, optional): The results in page order.
- `query` (string, optional)
- `sorts` (array, optional): The sort orders the store offers.
- `filters` (array, optional): The facets the store offers for this search, with their values.
- `total_pages` (integer | null, optional)
- `redirect_url` (string | null, optional): The page of the store that the query sent to instead of results (e.g. kopfhörer goes to /store/Headphones_old); then items is empty. Null for a normal search.
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Sony Store Germany products" do?

Searches the Sony Store Germany (sony.de/store) by free-text query, with the store's sort orders and filters (facets such as size, colour, price band, category), one page at a time with a page size. Returns the results with code, name, URL, picture, price, price before a discount, rating, stock, delivery, promotions and variants, plus the sorts and the filters the store offers for the query, and the total of results. Some words send the store to a landing page instead of results: then redirect_url names it and items is empty.

### How do I automatically search Sony Store Germany products on sony.de?

Ask an AI agent connected to Reduck to run reduck/sony.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/search-products

### Is there a sony.de API to search Sony Store Germany products?

You do not need one. "Search Sony Store Germany products" drives the real sony.de pages in a browser, so it works whether or not sony.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, sort, items, query, sorts, filters, total_pages, redirect_url, has_next_page, total_results.

### Do I need to be logged in to sony.de?

No. It only uses pages of sony.de that are reachable without signing in.

### Does it change anything on sony.de, or only read data?

It only reads. It looks things up on sony.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sony.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sony.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sony.de/search-products
