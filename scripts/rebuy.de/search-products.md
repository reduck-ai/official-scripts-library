# Search rebuy.de products

Automatically search rebuy.de products on rebuy.de. Search rebuy.de, the German shop for refurbished and used electronics, media and games, by free text, with the site's sort, its Lieferbar (in stock) and Nur Sale filters, a price range in euros, a category and the filters of its left column (memory, colour, condition grade...). Returns one page of 29 results: total_results, has_next_page, the categories and filters the page offers (pass their ids back), and items, each with id, url, name, category, price in EUR, price_from, list_price (the struck-through price new), condition, availability, rating, review_count, images and badges. A card that writes "ab" before its price (price_from true) shows the price of its cheapest condition grade in stock: the other grades cost more, and get-product gives each grade's price, stock, shipping and delivery. The search tolerates typos and returns products even for random letters; an empty result (message set) comes mostly from filters. Prices are for a buyer in Germany.

- Site: rebuy.de
- Address: `reduck/rebuy.de/search-products`
- Updated: 2026-12-10 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/rebuy.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/rebuy.de/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in rebuy.de's search box.
- `page` (integer, optional): Result page (29 results a page). has_next_page says when to stop; a page past the last one fails with a message.
- `sort` (string, optional): Sort order of the site: best_results (Beste Ergebnisse, the default), price_asc (Preis: aufsteigend), price_desc (Preis: absteigend).
- `category` (string, optional): A category id from categories of an earlier search with the same query, for example "1092" (Handy).
- `in_stock` (boolean, optional): Keep only products that can be bought now (the site's Lieferbar filter).
- `price_max` (number, optional): Maximum price in euros (the site's Preis filter).
- `price_min` (number, optional): Minimum price in euros (the site's Preis filter).
- `sale_only` (boolean, optional): Keep only reduced products (the site's Nur Sale filter).
- `refinements` (array, optional): Filters of the site's left column, each as given in filters[].options[].refinement of an earlier search with the same query, for example "f_prop_rom=256 GB" or "f_variant_availability=a1".

## Output

- `url` (string, required): The search page read.
- `page` (integer, required)
- `items` (array, required): The result cards in page order.
- `query` (string, required)
- `filters` (array, required): The filter groups of the left column (Speichergröße, Farbe, Zustand...), in the site's words. Pass an option's refinement back in refinements.
- `message` (string | null, required): What the page says when it finds nothing ("Leider haben wir keine Produkte gefunden! ..."). Null when there are results. rebuy.de's search is tolerant: a query of random letters still returns products; an empty result comes mostly from filters.
- `currency` (string, required): EUR: every price of rebuy.de is in euros.
- `categories` (array, required): The categories of the left column, with the count of results in each. Pass an id back as category.
- `has_next_page` (boolean, required): True when the site links a next page of results.
- `total_results` (integer, required): The number of products the site finds ("98 Artikel").

## FAQ

### What does "Search rebuy.de products" do?

Search rebuy.de, the German shop for refurbished and used electronics, media and games, by free text, with the site's sort, its Lieferbar (in stock) and Nur Sale filters, a price range in euros, a category and the filters of its left column (memory, colour, condition grade...). Returns one page of 29 results: total_results, has_next_page, the categories and filters the page offers (pass their ids back), and items, each with id, url, name, category, price in EUR, price_from, list_price (the struck-through price new), condition, availability, rating, review_count, images and badges. A card that writes "ab" before its price (price_from true) shows the price of its cheapest condition grade in stock: the other grades cost more, and get-product gives each grade's price, stock, shipping and delivery. The search tolerates typos and returns products even for random letters; an empty result (message set) comes mostly from filters. Prices are for a buyer in Germany.

### How do I automatically search rebuy.de products on rebuy.de?

Ask an AI agent connected to Reduck to run reduck/rebuy.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rebuy.de/search-products

### Is there a rebuy.de API to search rebuy.de products?

You do not need one. "Search rebuy.de products" drives the real rebuy.de pages in a browser, so it works whether or not rebuy.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, category, in_stock, price_max, price_min, sale_only, refinements.

### What does it return?

It returns url, page, items, query, filters, message, currency, categories, has_next_page, total_results.

### Do I need to be logged in to rebuy.de?

No. It only uses pages of rebuy.de that are reachable without signing in.

### Does it change anything on rebuy.de, or only read data?

It only reads. It looks things up on rebuy.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/rebuy.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rebuy.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/rebuy.de/search-products
