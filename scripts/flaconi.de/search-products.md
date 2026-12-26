# Search flaconi.de products

Automatically search flaconi.de products on flaconi.de. Search the German beauty shop flaconi.de by free text, with its own sort and filters: price range, reduced products only, brand, gender, scent, effect and product line. Returns one page of up to 48 results, sponsored ones included and marked: name, brand, price in euros, link, picture, price per unit, lowest price of the last 30 days, recommended retail price and badges. When a product has several sizes, the price is the one of the size the card shows, written "ab" (from). A result shows no rating, stock or delivery: Get flaconi.de product gives them. An empty list means that the shop found nothing.

- Site: flaconi.de
- Address: `reduck/flaconi.de/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flaconi.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flaconi.de/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 products each, plus sponsored ones. has_next_page says when to stop.
- `sort` (string, optional): Sort order: popular (Beliebteste, the default), price_asc (Niedrigster Preis), price_desc (Höchster Preis), newest (Neuheiten).
- `limit` (integer, optional): Maximum number of products to return from the page. Default: all of the page.
- `brands` (array, optional): Brand names as the shop writes them, for example "ALCINA" or "Redken".
- `gender` (array, optional): Geschlecht filter.
- `scents` (array, optional): Duftrichtung filter, as the shop writes it: frisch, blumig, holzig, fruchtig, ambriert.
- `series` (array, optional): Serie filter: product lines, as the shop writes them, for example "ck one".
- `effects` (array, optional): Wirkung filter, as the shop writes it, for example "Feuchtigkeitsspendend".
- `on_sale` (boolean, optional): True to keep only the products the shop marks as reduced (Nur Sonderangebote). Sponsored products can still appear.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The number of products the shop counts for this search. 0 when it finds nothing. Null past the last page.

## FAQ

### What does "Search flaconi.de products" do?

Search the German beauty shop flaconi.de by free text, with its own sort and filters: price range, reduced products only, brand, gender, scent, effect and product line. Returns one page of up to 48 results, sponsored ones included and marked: name, brand, price in euros, link, picture, price per unit, lowest price of the last 30 days, recommended retail price and badges. When a product has several sizes, the price is the one of the size the card shows, written "ab" (from). A result shows no rating, stock or delivery: Get flaconi.de product gives them. An empty list means that the shop found nothing.

### How do I automatically search flaconi.de products on flaconi.de?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/search-products

### Is there a flaconi.de API to search flaconi.de products?

You do not need one. "Search flaconi.de products" drives the real flaconi.de pages in a browser, so it works whether or not flaconi.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands, gender, scents, series, effects, on_sale, price_max, price_min.

### What does it return?

It returns url, page, items, query, has_next_page, total_results.

### Do I need to be logged in to flaconi.de?

No. It only uses pages of flaconi.de that are reachable without signing in.

### Does it change anything on flaconi.de, or only read data?

It only reads. It looks things up on flaconi.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flaconi.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flaconi.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flaconi.de/search-products
