# Search AUTODOC UK products

Automatically search AUTODOC UK products on autodoc.co.uk. Search the car parts, tyres, oils, tools and accessories of autodoc.co.uk (AUTODOC UK) by keyword or part number, with the site's sort and its brand and specification filters. Returns one page of results (20 a page): name, brand, article number, price in GBP, recommended retail price and discount when shown, core charge, unit price, sizes, delivery date, free shipping, pictures, rating, review count, condition, seller and specifications. The site counts 10000 results at most. An empty list only when the site says it found nothing. Prices and delivery are for Great Britain.

- Site: autodoc.co.uk
- Address: `reduck/autodoc.co.uk/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/search-products
```

## Input

- `query` (string, required): Keywords or a part number, e.g. "bosch oil filter" or "F 026 407 157". An EAN finds nothing on this site.
- `page` (integer, optional): Results page, 20 results each. A page after the last one is refused.
- `sort` (string, optional): The site's sort: recommended, price low to high, price high to low.
- `limit` (integer, optional): How many products of the page to return, from the first.
- `brands` (array, optional): Ids of the brands to keep, from filters.brands of a search with include_filters, e.g. ["30"] for BOSCH.
- `specifications` (array, optional): Specification filters to apply, from filters.specifications of a search with include_filters.
- `include_filters` (boolean, optional): Also return the brands and the specifications this search can be filtered by, with their ids.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `filters` (object | null, optional)
- `currency` (string, optional)
- `last_page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search AUTODOC UK products" do?

Search the car parts, tyres, oils, tools and accessories of autodoc.co.uk (AUTODOC UK) by keyword or part number, with the site's sort and its brand and specification filters. Returns one page of results (20 a page): name, brand, article number, price in GBP, recommended retail price and discount when shown, core charge, unit price, sizes, delivery date, free shipping, pictures, rating, review count, condition, seller and specifications. The site counts 10000 results at most. An empty list only when the site says it found nothing. Prices and delivery are for Great Britain.

### How do I automatically search AUTODOC UK products on autodoc.co.uk?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/search-products

### Is there a autodoc.co.uk API to search AUTODOC UK products?

You do not need one. "Search AUTODOC UK products" drives the real autodoc.co.uk pages in a browser, so it works whether or not autodoc.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands, specifications, include_filters.

### What does it return?

It returns page, items, filters, currency, last_page, has_next_page, total_results.

### Do I need to be logged in to autodoc.co.uk?

No. It only uses pages of autodoc.co.uk that are reachable without signing in.

### Does it change anything on autodoc.co.uk, or only read data?

It only reads. It looks things up on autodoc.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.co.uk/search-products
