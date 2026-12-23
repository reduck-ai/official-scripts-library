# Search Gaming.Gen.TR products

Automatically search Gaming.Gen.TR products on gaming.gen.tr. Search Gaming.Gen.TR, a Turkish PC and gaming shop, by free text, with its sort order and page. Returns one page of results (up to 18): each product's id, name, URL, price in Turkish lira (with the shop's label, such as "En Düşük" for a configurable system), picture, rating, whether it is in stock and the component lines a system card lists. A card shows no review count, stock line or delivery line: those fields are null; Get Gaming.Gen.TR product gives them. When the shop sends the search straight to one product's page, that product is the only result. An empty list means the shop found nothing. has_next_page is false on the last page.

- Site: gaming.gen.tr
- Address: `reduck/gaming.gen.tr/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gaming.gen.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: relevance (the shop's default), popularity, rating, date (newest), price (low to high), price-desc.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Gaming.Gen.TR products" do?

Search Gaming.Gen.TR, a Turkish PC and gaming shop, by free text, with its sort order and page. Returns one page of results (up to 18): each product's id, name, URL, price in Turkish lira (with the shop's label, such as "En Düşük" for a configurable system), picture, rating, whether it is in stock and the component lines a system card lists. A card shows no review count, stock line or delivery line: those fields are null; Get Gaming.Gen.TR product gives them. When the shop sends the search straight to one product's page, that product is the only result. An empty list means the shop found nothing. has_next_page is false on the last page.

### How do I automatically search Gaming.Gen.TR products on gaming.gen.tr?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/search-products

### Is there a gaming.gen.tr API to search Gaming.Gen.TR products?

You do not need one. "Search Gaming.Gen.TR products" drives the real gaming.gen.tr pages in a browser, so it works whether or not gaming.gen.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to gaming.gen.tr?

No. It only uses pages of gaming.gen.tr that are reachable without signing in.

### Does it change anything on gaming.gen.tr, or only read data?

It only reads. It looks things up on gaming.gen.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gaming.gen.tr/search-products
