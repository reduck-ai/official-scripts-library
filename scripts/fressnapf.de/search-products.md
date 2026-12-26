# Search Fressnapf.de products

Automatically search Fressnapf.de products on fressnapf.de. Search the Fressnapf Germany pet shop by free text, with its sort orders and its filters (brand, animal, food type, price and the others the site offers for that search), one page of 48 results at a time. Returns the products in page order (sponsored ones included) with their price in euros, the struck-through price and saving when reduced, the Friends members' price, unit price, picture, rating and review count, badges and number of variants; the filters the site offers for that search, with their values and counts, to pass back as filters; the total count and whether a next page exists. A search the site answers with a category (for example "hundefutter") returns that category's products. A search with no match returns an empty list. Delivery is shown on the product page only: get-product gives it.

- Site: fressnapf.de
- Address: `reduck/fressnapf.de/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fressnapf.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "hundeball" or "royal canin maxi".
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Relevanz), sales (Fressnapf präsentiert, the default), topSeller (Beliebtheit), price-asc, price-desc, dateActivated (Neuheiten), topRated, savingsRelative (Größter Rabatt).
- `filters` (array, optional): Filters as facet:value, e.g. "brand:KONG", taken from the filters field of an earlier search for the same query. Values of one facet are alternatives; different facets all apply.

## Output

- `url` (string, required): The page the search ended on (a category when the site sends the search there).
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort` (string | null, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "Search Fressnapf.de products" do?

Search the Fressnapf Germany pet shop by free text, with its sort orders and its filters (brand, animal, food type, price and the others the site offers for that search), one page of 48 results at a time. Returns the products in page order (sponsored ones included) with their price in euros, the struck-through price and saving when reduced, the Friends members' price, unit price, picture, rating and review count, badges and number of variants; the filters the site offers for that search, with their values and counts, to pass back as filters; the total count and whether a next page exists. A search the site answers with a category (for example "hundefutter") returns that category's products. A search with no match returns an empty list. Delivery is shown on the product page only: get-product gives it.

### How do I automatically search Fressnapf.de products on fressnapf.de?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/search-products

### Is there a fressnapf.de API to search Fressnapf.de products?

You do not need one. "Search Fressnapf.de products" drives the real fressnapf.de pages in a browser, so it works whether or not fressnapf.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, sorts, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to fressnapf.de?

No. It only uses pages of fressnapf.de that are reachable without signing in.

### Does it change anything on fressnapf.de, or only read data?

It only reads. It looks things up on fressnapf.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fressnapf.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fressnapf.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fressnapf.de/search-products
