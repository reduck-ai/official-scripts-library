# Search MUJI Europe products

Automatically search MUJI Europe products on muji.eu. Search a MUJI Europe shop (France, Germany or United Kingdom, chosen with market) by free text, through the shop's catalogue search, and return one page of 24 products: product id, name, SKU, brand, link, price and list price, currency, availability and image, plus the total count. Write the query in the language of the shop. Pass next_cursor back as cursor for the next page; it is null on the last page. The search box of the site uses another engine, so its results can differ in number and order. Ids belong to one shop: pass them to Get MUJI Europe product with the same market.

- Site: muji.eu
- Address: `reduck/muji.eu/search-products`
- Updated: 2026-11-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/search-products
```

## Input

- `query` (string, required): Free-text search in the language of the shop, for example "carnet" (france), "Notizbuch" (germany) or "notebook" (uk).
- `cursor` (string, optional): next_cursor of the previous page, to get the page after it. Omit for the first page.
- `market` (string, optional): The MUJI Europe shop: france (EUR), germany (EUR) or uk (GBP). Each shop has its own catalogue, ids and prices.

## Output

- `items` (array, required)
- `query` (string, required)
- `market` (string, required)
- `next_cursor` (string | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search MUJI Europe products" do?

Search a MUJI Europe shop (France, Germany or United Kingdom, chosen with market) by free text, through the shop's catalogue search, and return one page of 24 products: product id, name, SKU, brand, link, price and list price, currency, availability and image, plus the total count. Write the query in the language of the shop. Pass next_cursor back as cursor for the next page; it is null on the last page. The search box of the site uses another engine, so its results can differ in number and order. Ids belong to one shop: pass them to Get MUJI Europe product with the same market.

### How do I automatically search MUJI Europe products on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/search-products

### Is there a muji.eu API to search MUJI Europe products?

You do not need one. "Search MUJI Europe products" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor, market.

### What does it return?

It returns items, query, market, next_cursor, total_results.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It only reads. It looks things up on muji.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/search-products
