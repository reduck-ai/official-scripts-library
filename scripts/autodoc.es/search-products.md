# Search AUTODOC Spain products

Automatically search AUTODOC Spain products on autodoc.es. Search the car parts, tyres, oils and tools of autodoc.es (AUTODOC Spain) by keyword or part number, with the site's sort and its brand and specification filters. Returns one page of results (20 a page): name, brand, article number, EAN, price in EUR, recommended retail price and discount when shown, the refundable deposit that comes on top of the price, the smallest quantity sold, sizes, free delivery, pictures, rating, review count, condition, seller and characteristics. price is for one piece: some parts are sold only in pairs, see min_quantity, and set_price is the price of the quantity the shop preselects (2 brake discs, 4 tyres). The site counts 10000 results at most. An empty list only when the site says it found nothing. Prices and delivery are for Spain.

- Site: autodoc.es
- Address: `reduck/autodoc.es/search-products`
- Updated: 2026-12-29 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products
```

## Input

- `query` (string, required): Keywords or a part number, e.g. "filtro de aceite bosch" or "1 457 429 192".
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

### What does "Search AUTODOC Spain products" do?

Search the car parts, tyres, oils and tools of autodoc.es (AUTODOC Spain) by keyword or part number, with the site's sort and its brand and specification filters. Returns one page of results (20 a page): name, brand, article number, EAN, price in EUR, recommended retail price and discount when shown, the refundable deposit that comes on top of the price, the smallest quantity sold, sizes, free delivery, pictures, rating, review count, condition, seller and characteristics. price is for one piece: some parts are sold only in pairs, see min_quantity, and set_price is the price of the quantity the shop preselects (2 brake discs, 4 tyres). The site counts 10000 results at most. An empty list only when the site says it found nothing. Prices and delivery are for Spain.

### How do I automatically search AUTODOC Spain products on autodoc.es?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products

### Is there a autodoc.es API to search AUTODOC Spain products?

You do not need one. "Search AUTODOC Spain products" drives the real autodoc.es pages in a browser, so it works whether or not autodoc.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands, specifications, include_filters.

### What does it return?

It returns page, items, filters, currency, last_page, has_next_page, total_results.

### Do I need to be logged in to autodoc.es?

No. It only uses pages of autodoc.es that are reachable without signing in.

### Does it change anything on autodoc.es, or only read data?

It only reads. It looks things up on autodoc.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.es/search-products
