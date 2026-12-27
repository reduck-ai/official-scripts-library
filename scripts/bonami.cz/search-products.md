# Search Bonami.cz products

Automatically search Bonami.cz products on bonami.cz. Search the Czech home and furniture shop Bonami.cz by free text, with its sort order and its in-stock filter, 48 results a page. Each result gives its id, URL, name, brand, short parameters, price in CZK, the struck-through regular price when the card shows one, the price with the current discount code when the card shows it ("s kódem") and the card's full price text, badges as the card writes them (for example "-45 %", "-15 % s kódem", "Novinka"), pictures, the card's stock line (for example "Skladem · Poslední kousky" or "Doručíme od 4. 2. 2027"), rating out of 5 with its count, and colour variants. Returns total_results and has_next_page; an empty items list when nothing matches. Delivery is a promise for the Czech Republic: ships_to, delivery and shipping_price are null on results (Get Bonami product gives them).

- Site: bonami.cz
- Address: `reduck/bonami.cz/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonami.cz/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonami.cz/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "lampa".
- `page` (integer, optional): Result page, 48 results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: default (best sellers), nejvyssi-sleva (biggest discount), levne (cheapest), od-nejdrazsiho (most expensive), nejoblibenejsi (by rating).
- `in_stock` (boolean, optional): Only products in stock (the site's "Skladem" filter).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Bonami.cz products" do?

Search the Czech home and furniture shop Bonami.cz by free text, with its sort order and its in-stock filter, 48 results a page. Each result gives its id, URL, name, brand, short parameters, price in CZK, the struck-through regular price when the card shows one, the price with the current discount code when the card shows it ("s kódem") and the card's full price text, badges as the card writes them (for example "-45 %", "-15 % s kódem", "Novinka"), pictures, the card's stock line (for example "Skladem · Poslední kousky" or "Doručíme od 4. 2. 2027"), rating out of 5 with its count, and colour variants. Returns total_results and has_next_page; an empty items list when nothing matches. Delivery is a promise for the Czech Republic: ships_to, delivery and shipping_price are null on results (Get Bonami product gives them).

### How do I automatically search Bonami.cz products on bonami.cz?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/search-products

### Is there a bonami.cz API to search Bonami.cz products?

You do not need one. "Search Bonami.cz products" drives the real bonami.cz pages in a browser, so it works whether or not bonami.cz offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, in_stock.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to bonami.cz?

No. It only uses pages of bonami.cz that are reachable without signing in.

### Does it change anything on bonami.cz, or only read data?

It only reads. It looks things up on bonami.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonami.cz/search-products
