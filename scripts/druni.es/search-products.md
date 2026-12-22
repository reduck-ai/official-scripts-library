# Search Druni products

Automatically search Druni products on druni.es. Search druni.es (Spanish perfumery and cosmetics shop) by free text, as its search box does, with an optional brand, a sort by price and paging. Returns query, page, total, has_next_page, currency (EUR), the brand pages the search suggests (brands), and items: each product's id, name, brand, description line, url, price, list_price (the price before a discount, when the product is reduced), discount percent, images, category and capacity. A product with several sizes shows the price of its cheapest size, as the site does. An empty items list means Druni has no match.

- Site: druni.es
- Address: `reduck/druni.es/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/druni.es/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/druni.es/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "chanel" or "crema hidratante".
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `sort` (string, optional): Sort order.
- `brand` (string, optional): Keep only this brand, as the site writes it in brand (e.g. "CHANEL").
- `page_size` (integer, optional): Results per page.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `brands` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Druni products" do?

Search druni.es (Spanish perfumery and cosmetics shop) by free text, as its search box does, with an optional brand, a sort by price and paging. Returns query, page, total, has_next_page, currency (EUR), the brand pages the search suggests (brands), and items: each product's id, name, brand, description line, url, price, list_price (the price before a discount, when the product is reduced), discount percent, images, category and capacity. A product with several sizes shows the price of its cheapest size, as the site does. An empty items list means Druni has no match.

### How do I automatically search Druni products on druni.es?

Ask an AI agent connected to Reduck to run reduck/druni.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/search-products

### Is there a druni.es API to search Druni products?

You do not need one. "Search Druni products" drives the real druni.es pages in a browser, so it works whether or not druni.es offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, page_size.

### What does it return?

It returns page, items, query, total, brands, currency, has_next_page.

### Do I need to be logged in to druni.es?

No. It only uses pages of druni.es that are reachable without signing in.

### Does it change anything on druni.es, or only read data?

It only reads. It looks things up on druni.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/druni.es/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/druni.es/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/druni.es/search-products
