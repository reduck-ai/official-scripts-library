# Search Euronics Germany products

Automatically search Euronics Germany products on euronics.de. Search EURONICS Germany (euronics.de) by free-text query, with the site's sort orders (best results, lowest price, highest price), a price range in euros and the German postcode to shop for: prices, offers and shipping costs change with the place, which ships_to names. Returns one page of up to 24 products: article number (the id Get Euronics Germany product takes), link, name, brand, barcode number, price and the struck-through price with its label (UVP) and saving, rating as the stars of the card, picture and shipping cost, plus the total count, page count and has_next_page. Euronics sends some queries (a category word) to a category page: redirect_url then gives it, and the results are the products it lists. A query with no match returns an empty list. A postcode the shop does not know fails with an error that says so. Texts are in German.

- Site: euronics.de
- Address: `reduck/euronics.de/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/euronics.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/euronics.de/search-products
```

## Input

- `query` (string, required): Search terms, for example iphone 17 or waschmaschine.
- `page` (integer, optional): Results page, from 1.
- `sort` (string, optional): relevance (Beste Ergebnisse), price_asc (Niedrigster Preis) or price_desc (Höchster Preis).
- `zipCode` (string, optional): German postcode the prices and shipping costs are for, for example 80331. Without it, the site picks a place from the visitor's address: ships_to says which.
- `max_price` (number, optional): Highest price in euros.
- `min_price` (number, optional): Lowest price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, optional)
- `page_count` (integer | null, optional)
- `redirect_url` (string | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Euronics Germany products" do?

Search EURONICS Germany (euronics.de) by free-text query, with the site's sort orders (best results, lowest price, highest price), a price range in euros and the German postcode to shop for: prices, offers and shipping costs change with the place, which ships_to names. Returns one page of up to 24 products: article number (the id Get Euronics Germany product takes), link, name, brand, barcode number, price and the struck-through price with its label (UVP) and saving, rating as the stars of the card, picture and shipping cost, plus the total count, page count and has_next_page. Euronics sends some queries (a category word) to a category page: redirect_url then gives it, and the results are the products it lists. A query with no match returns an empty list. A postcode the shop does not know fails with an error that says so. Texts are in German.

### How do I automatically search Euronics Germany products on euronics.de?

Ask an AI agent connected to Reduck to run reduck/euronics.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/search-products

### Is there a euronics.de API to search Euronics Germany products?

You do not need one. "Search Euronics Germany products" drives the real euronics.de pages in a browser, so it works whether or not euronics.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode, max_price, min_price.

### What does it return?

It returns url, page, items, query, currency, page_count, redirect_url, has_next_page, total_results.

### Do I need to be logged in to euronics.de?

No. It only uses pages of euronics.de that are reachable without signing in.

### Does it change anything on euronics.de, or only read data?

It only reads. It looks things up on euronics.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/euronics.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/euronics.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/euronics.de/search-products
