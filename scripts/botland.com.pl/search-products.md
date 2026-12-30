# Search Botland products

Automatically search Botland products on botland.com.pl. Search Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, by free text, with the shop's sort orders, price range and filters (category, producer, in stock). Returns one page of products as the results show them: product id, link, name, article number, price in zloty (PLN) with VAT and without, the price before a discount and the lowest price of the last 30 days when shown, picture, the dispatch or stock line, rating, review count and badges, plus the total count, has_next_page and the filters the page offers, each with the string to pass back. shipping_price is 0 when the card says delivery is free; otherwise a card shows no delivery price, and Get Botland product gives it. The shop lists the 200 best matches at most. A search with no match returns an empty list, as does a page past the last one. Texts are in Polish.

- Site: botland.com.pl
- Address: `reduck/botland.com.pl/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/botland.com.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/search-products
```

## Input

- `query` (string, required): Free text, for example "raspberry pi 5", or an article number such as RPI-23905.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The shop's sort order.
- `filters` (array, optional): Filters, each as group:value taken from filters of an earlier call, for example "producent:adafruit", "kategorie:elektronika" or "w-magazynie:1" (in stock). Values of one group are alternatives; different groups all apply.
- `page_size` (integer, optional): Products per page, as the shop offers: 24, 48 or 120.
- `price_max` (number, optional): Highest price in zloty (PLN), VAT included.
- `price_min` (number, optional): Lowest price in zloty (PLN), VAT included.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products in page order. Empty when nothing matches.
- `query` (string, required)
- `filters` (array, required): The filters the page offers for this search.
- `currency` (string | null, required): The currency of the prices, as a code: PLN.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The count the page states. The shop stops at 200.

## FAQ

### What does "Search Botland products" do?

Search Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, by free text, with the shop's sort orders, price range and filters (category, producer, in stock). Returns one page of products as the results show them: product id, link, name, article number, price in zloty (PLN) with VAT and without, the price before a discount and the lowest price of the last 30 days when shown, picture, the dispatch or stock line, rating, review count and badges, plus the total count, has_next_page and the filters the page offers, each with the string to pass back. shipping_price is 0 when the card says delivery is free; otherwise a card shows no delivery price, and Get Botland product gives it. The shop lists the 200 best matches at most. A search with no match returns an empty list, as does a page past the last one. Texts are in Polish.

### How do I automatically search Botland products on botland.com.pl?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/search-products

### Is there a botland.com.pl API to search Botland products?

You do not need one. "Search Botland products" drives the real botland.com.pl pages in a browser, so it works whether or not botland.com.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, page_size, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to botland.com.pl?

No. It only uses pages of botland.com.pl that are reachable without signing in.

### Does it change anything on botland.com.pl, or only read data?

It only reads. It looks things up on botland.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/botland.com.pl/search-products
