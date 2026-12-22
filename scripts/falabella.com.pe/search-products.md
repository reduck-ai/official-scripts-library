# Search Falabella Peru products

Automatically search Falabella Peru products on falabella.com.pe. Search falabella.com.pe (Falabella's Peruvian store, prices in soles) by free text, with its sort orders and paging (48 results a page). Each result gives its product id and URL (for Get Falabella Peru product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, the discount badge, pictures, rating and review count, the card's delivery sticker (Llega mañana, Envío gratis), sponsored and best-seller flags, badges and colors. Falabella can answer a search with a category or collection page: the script then returns that page's products, and url says which page it was. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

- Site: falabella.com.pe
- Address: `reduck/falabella.com.pe/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/falabella.com.pe/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/search-products
```

## Input

- `query` (string, required): Free-text search.
- `page` (integer, optional): Result page, 48 results a page.
- `sort` (string, optional): Sort order: recommended (Falabella's default), price_asc, price_desc, brand, rating (best rated).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): PEN: falabella.com.pe is Falabella's Peruvian store, in soles (S/).
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Falabella Peru products" do?

Search falabella.com.pe (Falabella's Peruvian store, prices in soles) by free text, with its sort orders and paging (48 results a page). Each result gives its product id and URL (for Get Falabella Peru product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, the discount badge, pictures, rating and review count, the card's delivery sticker (Llega mañana, Envío gratis), sponsored and best-seller flags, badges and colors. Falabella can answer a search with a category or collection page: the script then returns that page's products, and url says which page it was. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

### How do I automatically search Falabella Peru products on falabella.com.pe?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/search-products

### Is there a falabella.com.pe API to search Falabella Peru products?

You do not need one. "Search Falabella Peru products" drives the real falabella.com.pe pages in a browser, so it works whether or not falabella.com.pe offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to falabella.com.pe?

No. It only uses pages of falabella.com.pe that are reachable without signing in.

### Does it change anything on falabella.com.pe, or only read data?

It only reads. It looks things up on falabella.com.pe and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/falabella.com.pe/search-products
