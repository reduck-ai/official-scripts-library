# Search Azerty.nl products

Automatically search Azerty.nl products on azerty.nl. Search the products of Azerty.nl by free text, with the shop's sort orders and page size. Returns one page of results: each product's URL, article number, name, short specifications, price in euros with and without VAT, picture, delivery line and labels, and whether a next page exists. A search with no match returns an empty list. When the shop answers the search with a product page, that one product is returned. When Azerty refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: azerty.nl
- Address: `reduck/azerty.nl/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/azerty.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/azerty.nl/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: popularity (the shop's default), newest, price_asc, price_desc, name_asc, name_desc.
- `limit` (integer, optional): Products per page, as the shop offers: 12, 24 or 36.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Azerty.nl products" do?

Search the products of Azerty.nl by free text, with the shop's sort orders and page size. Returns one page of results: each product's URL, article number, name, short specifications, price in euros with and without VAT, picture, delivery line and labels, and whether a next page exists. A search with no match returns an empty list. When the shop answers the search with a product page, that one product is returned. When Azerty refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically search Azerty.nl products on azerty.nl?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/search-products

### Is there a azerty.nl API to search Azerty.nl products?

You do not need one. "Search Azerty.nl products" drives the real azerty.nl pages in a browser, so it works whether or not azerty.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to azerty.nl?

No. It only uses pages of azerty.nl that are reachable without signing in.

### Does it change anything on azerty.nl, or only read data?

It only reads. It looks things up on azerty.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/azerty.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/azerty.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/azerty.nl/search-products
