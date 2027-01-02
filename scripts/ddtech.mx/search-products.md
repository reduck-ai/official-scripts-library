# Search DD Tech products

Automatically search DD Tech products on ddtech.mx. Search DD Tech (ddtech.mx), a Mexican computer and components store, by free text. Returns one page of products with their price in Mexican pesos, the struck-through price when discounted, stock count, the store's labels (Con descuento, Nuevo, Envío gratis), brand, category and picture. Optional: page, limit, and in_stock_only (the store's "Solo con existencias" filter). The store shows no ratings and gives its shipping price only in the cart.

- Site: ddtech.mx
- Address: `reduck/ddtech.mx/search-products`
- Updated: 2026-12-29 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ddtech.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/search-products
```

## Input

- `query` (string, required): Free-text search.
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `limit` (integer, optional): Results per page.
- `in_stock_only` (boolean, optional): Only products in stock, as the store's "Solo con existencias" filter.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): Number of matching products.
- `currency` (string, required): MXN
- `has_next_page` (boolean, required)

## FAQ

### What does "Search DD Tech products" do?

Search DD Tech (ddtech.mx), a Mexican computer and components store, by free text. Returns one page of products with their price in Mexican pesos, the struck-through price when discounted, stock count, the store's labels (Con descuento, Nuevo, Envío gratis), brand, category and picture. Optional: page, limit, and in_stock_only (the store's "Solo con existencias" filter). The store shows no ratings and gives its shipping price only in the cart.

### How do I automatically search DD Tech products on ddtech.mx?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/search-products

### Is there a ddtech.mx API to search DD Tech products?

You do not need one. "Search DD Tech products" drives the real ddtech.mx pages in a browser, so it works whether or not ddtech.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, in_stock_only.

### What does it return?

It returns page, items, query, total, currency, has_next_page.

### Do I need to be logged in to ddtech.mx?

No. It only uses pages of ddtech.mx that are reachable without signing in.

### Does it change anything on ddtech.mx, or only read data?

It only reads. It looks things up on ddtech.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ddtech.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ddtech.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ddtech.mx/search-products
