# Search Mercado Livre products

Automatically search Mercado Livre products on mercadolivre.com.br. Search Mercado Livre Brazil (mercadolivre.com.br) by free-text query, with the site's sort (relevance, lowest price, highest price) and price range. Returns one page of up to 48 results: query, page, url, the total as the page writes it ("575 resultados"), currency, has_next_page, the sorts offered, and items. Each item has its listing id, catalog product id, url (the link Get Mercado Livre product takes), name, price, list price before a discount, discount label ("49% OFF"), price note ("no Pix"), installments line, images, seller, official store flag, rating, the delivery line as the card shows it ("Hoje | Grátis"), shipping price (0 when the card says delivery is free), condition ("Usado", "Recondicionado"), badges ("MAIS VENDIDO"), sponsored flag and the card's other buying option. Mercado Livre may widen a query to a category and brand on its own; the url shows where it went. A query with no match returns an empty list. When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

- Site: mercadolivre.com.br
- Address: `reduck/mercadolivre.com.br/search-products`
- Updated: 2026-12-17 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolivre.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): relevance (Mais relevantes, the default), price_asc (Menor preço), price_desc (Maior preço).
- `price_max` (number, optional): Maximum price in reais (BRL).
- `price_min` (number, optional): Minimum price in reais (BRL).

## Output

- `url` (string, required): The search page read, after Mercado Livre's own redirects.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price: BRL.
- `has_next_page` (boolean, required)
- `sorts` (array, optional)
- `total_results` (string | null, optional): The count as the page writes it, e.g. "575 resultados".

## FAQ

### What does "Search Mercado Livre products" do?

Search Mercado Livre Brazil (mercadolivre.com.br) by free-text query, with the site's sort (relevance, lowest price, highest price) and price range. Returns one page of up to 48 results: query, page, url, the total as the page writes it ("575 resultados"), currency, has_next_page, the sorts offered, and items. Each item has its listing id, catalog product id, url (the link Get Mercado Livre product takes), name, price, list price before a discount, discount label ("49% OFF"), price note ("no Pix"), installments line, images, seller, official store flag, rating, the delivery line as the card shows it ("Hoje | Grátis"), shipping price (0 when the card says delivery is free), condition ("Usado", "Recondicionado"), badges ("MAIS VENDIDO"), sponsored flag and the card's other buying option. Mercado Livre may widen a query to a category and brand on its own; the url shows where it went. A query with no match returns an empty list. When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

### How do I automatically search Mercado Livre products on mercadolivre.com.br?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/search-products

### Is there a mercadolivre.com.br API to search Mercado Livre products?

You do not need one. "Search Mercado Livre products" drives the real mercadolivre.com.br pages in a browser, so it works whether or not mercadolivre.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min.

### What does it return?

It returns url, page, items, query, sorts, currency, has_next_page, total_results.

### Do I need to be logged in to mercadolivre.com.br?

No. It only uses pages of mercadolivre.com.br that are reachable without signing in.

### Does it change anything on mercadolivre.com.br, or only read data?

It only reads. It looks things up on mercadolivre.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolivre.com.br/search-products
