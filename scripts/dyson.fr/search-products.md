# Search Dyson products (France)

Automatically search Dyson products (France) on dyson.fr. Search the Dyson France store by keywords, with its filters and sort orders.

- Site: dyson.fr
- Address: `reduck/dyson.fr/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find products in the French store and compare their prices. You get 24 results a page, each with its code, name, link, type, category, prices, saving, recycling fee, stock status, rating and repairability index. It also gives the filters that the search offers, so you can narrow the results. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.fr/search-products
```

## Input

- `query` (string, required): Search words, in any language, for example "aspirateur sans fil" or a product code such as 494724-01.
- `page` (integer, optional): Results page, starting at 1, 24 results a page.
- `sort` (string, optional): Order of the results, as the store offers it: relevance, biggest discount first, name A to Z or Z to A, machines first, accessories first, spare parts first, articles first.
- `refinements` (array, optional): Filters to apply, each as given in facets[].values[].refinement of an earlier search, for example "documentType:FINISHED_GOODS" for machines only.

## Output

- `page` (integer, required)
- `items` (array, required): The results of this page, in the store's order.
- `query` (string, required)
- `facets` (array, required): The filters the search offers for this query.
- `country` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `sorts` (array, optional): The orders the search offers.
- `refinements` (array, optional)
- `total_pages` (integer | null, optional)
- `redirect_url` (string | null, optional): The page Dyson opens for this query instead of its results, when it has one.
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Dyson products (France)" do?

Search the Dyson France store (dyson.fr) with keywords, 24 results a page, in any of the store's orders and with its filters (type, category, color, compatibility...). Returns the total, the page count, whether a next page exists, the orders and filters the search offers for this query (each filter value with the refinement to pass back) and, for each result, its product code, name, link, image, type (machine, accessory, spare part), category, price, price before discount, saving and currency, recycling fee, badge, stock status, rating, review count and rating breakdown, highlights, description, warranty, instalment offer and repairability index. A query Dyson sends to a page of its own also gives that page as redirect_url. A query with no match and a page after the last one return an empty list.

### How do I automatically search Dyson products (France) on dyson.fr?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/search-products

### Is there a dyson.fr API to search Dyson products (France)?

You do not need one. "Search Dyson products (France)" drives the real dyson.fr pages in a browser, so it works whether or not dyson.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, refinements.

### What does it return?

It returns page, sort, items, query, sorts, facets, country, refinements, total_pages, redirect_url, has_next_page, total_results.

### Do I need to be logged in to dyson.fr?

No. It only uses pages of dyson.fr that are reachable without signing in.

### Does it change anything on dyson.fr, or only read data?

It only reads. It looks things up on dyson.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.fr/search-products
