# Search escarpe.it products

Automatically search escarpe.it products on escarpe.it. Search escarpe.it, the Italian shoe and fashion shop, by free text, one page of up to 72 products at a time, with the page's sort (newest, lowest or highest price). Each product has its id, link, brand, name as the card writes it, price in euros, the regular price and the lowest price of the last 30 days that the card strikes through with their discounts, pictures, badges (for example "Occasione" or an extra-discount code), colour and whether it is sponsored. Returns the result count the page shows and the page count; pass page for the next pages. Cards show no rating, stock or delivery: those fields are null, and Get escarpe.it product gives them. A search with no match returns an empty list.

- Site: escarpe.it
- Address: `reduck/escarpe.it/search-products`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/escarpe.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/escarpe.it/search-products
```

## Input

- `query` (string, required): Free-text search, for example "nike air max".
- `page` (integer, optional): Result page, 72 products a page. total_pages says when to stop.
- `sort` (string, optional): The page's "Ordina per": created-desc (Novità, newest first), price-asc (Prezzo più basso), price-desc (Prezzo più alto). Omit for the site's relevance order.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: every price of the shop is in euros.
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional): The product count the page shows.

## FAQ

### What does "Search escarpe.it products" do?

Search escarpe.it, the Italian shoe and fashion shop, by free text, one page of up to 72 products at a time, with the page's sort (newest, lowest or highest price). Each product has its id, link, brand, name as the card writes it, price in euros, the regular price and the lowest price of the last 30 days that the card strikes through with their discounts, pictures, badges (for example "Occasione" or an extra-discount code), colour and whether it is sponsored. Returns the result count the page shows and the page count; pass page for the next pages. Cards show no rating, stock or delivery: those fields are null, and Get escarpe.it product gives them. A search with no match returns an empty list.

### How do I automatically search escarpe.it products on escarpe.it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/search-products

### Is there a escarpe.it API to search escarpe.it products?

You do not need one. "Search escarpe.it products" drives the real escarpe.it pages in a browser, so it works whether or not escarpe.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, total_pages, total_results.

### Do I need to be logged in to escarpe.it?

No. It only uses pages of escarpe.it that are reachable without signing in.

### Does it change anything on escarpe.it, or only read data?

It only reads. It looks things up on escarpe.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/escarpe.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/escarpe.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/escarpe.it/search-products
