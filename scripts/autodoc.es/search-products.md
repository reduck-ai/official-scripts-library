# Search AUTODOC Spain products

Automatically search AUTODOC Spain products on autodoc.es. Search the car parts of autodoc.es (AUTODOC Spain) by keyword or part number. Returns one page of results (20 a page) with name, brand, article number, price in EUR, recommended retail price and discount when shown, pictures, rating, review count, condition and seller line, plus the total the site counts. An empty list only when the site says it found nothing.

- Site: autodoc.es
- Address: `reduck/autodoc.es/search-products`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products
```

## Input

- `query` (string, required): Keywords or a part number, e.g. "filtro de aceite bosch" or "1 457 429 192".
- `page` (integer, optional): Results page, 20 results each.

## Output

- `items` (array, required)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search AUTODOC Spain products" do?

Search the car parts of autodoc.es (AUTODOC Spain) by keyword or part number. Returns one page of results (20 a page) with name, brand, article number, price in EUR, recommended retail price and discount when shown, pictures, rating, review count, condition and seller line, plus the total the site counts. An empty list only when the site says it found nothing.

### How do I automatically search AUTODOC Spain products on autodoc.es?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products

### Is there a autodoc.es API to search AUTODOC Spain products?

You do not need one. "Search AUTODOC Spain products" drives the real autodoc.es pages in a browser, so it works whether or not autodoc.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, currency, has_next_page, total_results.

### Do I need to be logged in to autodoc.es?

No. It only uses pages of autodoc.es that are reachable without signing in.

### Does it change anything on autodoc.es, or only read data?

It only reads. It looks things up on autodoc.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.es/search-products
