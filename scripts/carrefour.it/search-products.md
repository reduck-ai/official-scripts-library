# Search Carrefour Italy products

Automatically search Carrefour Italy products on carrefour.it. Search Carrefour.it (Italy), the online supermarket, by free text or barcode, with the site's sorts and filters (category, promotion, brand, dietary labels). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id and link (Get Carrefour Italy product takes either), name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date, coupon (a multi-buy or basket offer, with its condition), dietary labels, picture and availability. Some words, such as "latte" or "vino", are answered by the site with a whole category: its products are then returned, with its link in url. zipCode, an Italian postcode (CAP), sets the place to deliver to: the range, prices and stock are then those of the store that serves it, ships_to names it, delivery is the first delivery slot and delivery_costs the delivery cost by basket. Without it, the site shows its default online range and names no place. A postcode the site does not know or does not deliver to is refused. Cards show no rating. Sponsored products are not returned. A search with no match, or a page past the last one, returns an empty list. Texts are in Italian.

- Site: carrefour.it
- Address: `reduck/carrefour.it/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.it/search-products
```

## Input

- `query` (string, required): Free-text search, or a barcode.
- `page` (integer, optional)
- `sort` (string, optional): The site's sort: relevance, name, price up, price down, promotions first.
- `limit` (integer, optional): The site shows 25.
- `filters` (array, optional): Filters of this search, each as the filter of a value in the filters of an earlier result, e.g. "Brand:Milka" or "Promozioni:OFFERTA". Values of one group are alternatives; different groups all apply.
- `zipCode` (string, optional): An Italian postcode (CAP) to deliver to, e.g. 20132.

## Output

- `url` (string, required): The page the site answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The place the site names, e.g. "Milano, 20132". Null without zipCode: the site names none.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): 0 when nothing matches. Null past the last page, where the site gives no count.
- `delivery_costs` (array, required): The delivery cost by basket, in the site's words. Empty without zipCode.

## FAQ

### What does "Search Carrefour Italy products" do?

Search Carrefour.it (Italy), the online supermarket, by free text or barcode, with the site's sorts and filters (category, promotion, brand, dietary labels). Returns the total results, has_next_page, the filters the search offers (pass a value's filter back in filters), and for each product its id and link (Get Carrefour Italy product takes either), name, brand, price in euros with the struck-through price, discount, unit price, the promotion label with its end date, coupon (a multi-buy or basket offer, with its condition), dietary labels, picture and availability. Some words, such as "latte" or "vino", are answered by the site with a whole category: its products are then returned, with its link in url. zipCode, an Italian postcode (CAP), sets the place to deliver to: the range, prices and stock are then those of the store that serves it, ships_to names it, delivery is the first delivery slot and delivery_costs the delivery cost by basket. Without it, the site shows its default online range and names no place. A postcode the site does not know or does not deliver to is refused. Cards show no rating. Sponsored products are not returned. A search with no match, or a page past the last one, returns an empty list. Texts are in Italian.

### How do I automatically search Carrefour Italy products on carrefour.it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/search-products

### Is there a carrefour.it API to search Carrefour Italy products?

You do not need one. "Search Carrefour Italy products" drives the real carrefour.it pages in a browser, so it works whether or not carrefour.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode.

### What does it return?

It returns url, page, items, query, filters, currency, ships_to, has_next_page, total_results, delivery_costs.

### Do I need to be logged in to carrefour.it?

No. It only uses pages of carrefour.it that are reachable without signing in.

### Does it change anything on carrefour.it, or only read data?

It only reads. It looks things up on carrefour.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.it/search-products
