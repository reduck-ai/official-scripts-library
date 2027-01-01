# Search CEF products

Automatically search CEF products on cef.co.uk. Search CEF (cef.co.uk, the UK electrical wholesaler) by keyword or part number, with its sort order and page size. Returns one page of results: total, page, per_page, has_next_page, currency (GBP) and items, each with its id, url, name, brand, stock and part codes, price including VAT and price_ex_vat, list_price when a sale price shows, bulk savings tiers, clearance flag, picture, availability (the delivery stock line of the card), stock level, Trustpilot rating and review count. Delivery is a single UK-wide promise on CEF (free over £50), so delivery, shipping_price and ships_to are null on a card. An empty list means CEF found nothing for the query.

- Site: cef.co.uk
- Address: `reduck/cef.co.uk/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cef.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/search-products
```

## Input

- `query` (string, required): Keyword or part number.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort By: relevance, popularity (Most Popular), newest, price_asc (Price Low-High), price_desc (Price High-Low).
- `per_page` (integer, optional): Products per page, as the site offers: 12, 24 or 48.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required)
- `per_page` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search CEF products" do?

Search CEF (cef.co.uk, the UK electrical wholesaler) by keyword or part number, with its sort order and page size. Returns one page of results: total, page, per_page, has_next_page, currency (GBP) and items, each with its id, url, name, brand, stock and part codes, price including VAT and price_ex_vat, list_price when a sale price shows, bulk savings tiers, clearance flag, picture, availability (the delivery stock line of the card), stock level, Trustpilot rating and review count. Delivery is a single UK-wide promise on CEF (free over £50), so delivery, shipping_price and ships_to are null on a card. An empty list means CEF found nothing for the query.

### How do I automatically search CEF products on cef.co.uk?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/search-products

### Is there a cef.co.uk API to search CEF products?

You do not need one. "Search CEF products" drives the real cef.co.uk pages in a browser, so it works whether or not cef.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, per_page.

### What does it return?

It returns page, items, query, total, currency, per_page, has_next_page.

### Do I need to be logged in to cef.co.uk?

No. It only uses pages of cef.co.uk that are reachable without signing in.

### Does it change anything on cef.co.uk, or only read data?

It only reads. It looks things up on cef.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cef.co.uk/search-products
