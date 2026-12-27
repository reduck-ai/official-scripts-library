# Search Carrefour Belgium products

Automatically search Carrefour Belgium products on carrefour.be. Search Carrefour.be (Belgium) by free-text query, 36 results a page, with the site's sorts (relevance, promotions first, price, name) and its promotion filter. Returns the total results, has_next_page, and for each product its id (Get Carrefour Belgium product takes it), link, name, brand, price in euros with the struck-through price, unit price, how it is sold, picture, the promotion label with its end date, badges, and availability ("Indisponible" when the card says so, else null). Prices are those of the online shop for a visitor who chose no store. A search with no match returns an empty list. Texts are in French.

- Site: carrefour.be
- Address: `reduck/carrefour.be/search-products`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.be/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional)
- `limit` (integer, optional)
- `on_promotion` (boolean, optional)

## Output

- `items` (array, required)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Carrefour Belgium products" do?

Search Carrefour.be (Belgium) by free-text query, 36 results a page, with the site's sorts (relevance, promotions first, price, name) and its promotion filter. Returns the total results, has_next_page, and for each product its id (Get Carrefour Belgium product takes it), link, name, brand, price in euros with the struck-through price, unit price, how it is sold, picture, the promotion label with its end date, badges, and availability ("Indisponible" when the card says so, else null). Prices are those of the online shop for a visitor who chose no store. A search with no match returns an empty list. Texts are in French.

### How do I automatically search Carrefour Belgium products on carrefour.be?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/search-products

### Is there a carrefour.be API to search Carrefour Belgium products?

You do not need one. "Search Carrefour Belgium products" drives the real carrefour.be pages in a browser, so it works whether or not carrefour.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, on_promotion.

### What does it return?

It returns items, currency, has_next_page, total_results.

### Do I need to be logged in to carrefour.be?

No. It only uses pages of carrefour.be that are reachable without signing in.

### Does it change anything on carrefour.be, or only read data?

It only reads. It looks things up on carrefour.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.be/search-products
