# Search Mercado Libre Argentina products

Automatically search Mercado Libre Argentina products on mercadolibre.com.ar. Search Mercado Libre Argentina (mercadolibre.com.ar) by keyword, one results page (about 48 to 50) at a time, with an optional sort by price. Returns each result's listing id, catalog id, name, product link, price and price before the discount in Argentine pesos, discount label, picture, rating, seller, delivery line, badge and sponsored flag, plus the result count as the site states it. A search with no match or a page past the last returns an empty list. Run it from Argentina: the site answers for another country elsewhere.

- Site: mercadolibre.com.ar
- Address: `reduck/mercadolibre.com.ar/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolibre.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/search-products
```

## Input

- `query` (string, required): Keywords, e.g. 'auriculares bluetooth'.
- `page` (integer, optional): Results page, about 50 results each.
- `sort` (string, optional): Sort order: relevance (Más relevantes, the default), price_asc (Menor precio), price_desc (Mayor precio).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): ARS: the pesos of every price, unless an item gives its own.
- `total_text` (string | null, required): The result count as the page writes it, e.g. '+9.999 resultados'. Null when the page shows none.

## FAQ

### What does "Search Mercado Libre Argentina products" do?

Search Mercado Libre Argentina (mercadolibre.com.ar) by keyword, one results page (about 48 to 50) at a time, with an optional sort by price. Returns each result's listing id, catalog id, name, product link, price and price before the discount in Argentine pesos, discount label, picture, rating, seller, delivery line, badge and sponsored flag, plus the result count as the site states it. A search with no match or a page past the last returns an empty list. Run it from Argentina: the site answers for another country elsewhere.

### How do I automatically search Mercado Libre Argentina products on mercadolibre.com.ar?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/search-products

### Is there a mercadolibre.com.ar API to search Mercado Libre Argentina products?

You do not need one. "Search Mercado Libre Argentina products" drives the real mercadolibre.com.ar pages in a browser, so it works whether or not mercadolibre.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, total_text.

### Do I need to be logged in to mercadolibre.com.ar?

No. It only uses pages of mercadolibre.com.ar that are reachable without signing in.

### Does it change anything on mercadolibre.com.ar, or only read data?

It only reads. It looks things up on mercadolibre.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolibre.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolibre.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolibre.com.ar/search-products
