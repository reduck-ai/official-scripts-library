# Search AUTODOC Germany products

Automatically search AUTODOC Germany products on autodoc.de. Search the car parts, tyres, oils and tools of autodoc.de (AUTODOC Germany) by keyword or part number, with the site's sort and filters. Returns one page of 20 results with name, brand, article number, EAN, price in EUR, the recommended retail price (rrp) and discount when shown, the smallest quantity sold and its price, the refundable deposit (Pfand) that comes on top of the price, pictures, rating, review count, condition, seller, pack sizes, and free delivery when the shop says so; then the total the site counts and, with include_filters, the filters it offers. price is for one piece: many parts are sold only in pairs or sets, see min_quantity. list_price is null when the shop strikes out no price: it compares with the recommended retail price. An empty list only when the site says it found nothing. The shop takes no postcode or country on its pages.

- Site: autodoc.de
- Address: `reduck/autodoc.de/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.de/search-products
```

## Input

- `query` (string, required): Keywords or a part number, e.g. "bosch bremsscheibe" or "0 986 478 853".
- `page` (integer, optional): Results page, 20 results each.
- `sort` (string, optional): The site's order (recommended), or by price.
- `filters` (array, optional): Filter ids that a search with include_filters returned for the same query, e.g. "supplier[]=30" for BOSCH.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search, often more than 1,000 options.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search AUTODOC Germany products" do?

Search the car parts, tyres, oils and tools of autodoc.de (AUTODOC Germany) by keyword or part number, with the site's sort and filters. Returns one page of 20 results with name, brand, article number, EAN, price in EUR, the recommended retail price (rrp) and discount when shown, the smallest quantity sold and its price, the refundable deposit (Pfand) that comes on top of the price, pictures, rating, review count, condition, seller, pack sizes, and free delivery when the shop says so; then the total the site counts and, with include_filters, the filters it offers. price is for one piece: many parts are sold only in pairs or sets, see min_quantity. list_price is null when the shop strikes out no price: it compares with the recommended retail price. An empty list only when the site says it found nothing. The shop takes no postcode or country on its pages.

### How do I automatically search AUTODOC Germany products on autodoc.de?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/search-products

### Is there a autodoc.de API to search AUTODOC Germany products?

You do not need one. "Search AUTODOC Germany products" drives the real autodoc.de pages in a browser, so it works whether or not autodoc.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, include_filters.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to autodoc.de?

No. It only uses pages of autodoc.de that are reachable without signing in.

### Does it change anything on autodoc.de, or only read data?

It only reads. It looks things up on autodoc.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.de/search-products
