# Search Leroy Merlin Poland products

Automatically search Leroy Merlin Poland products on leroymerlin.pl. Search leroymerlin.pl by free-text query, with the site's sort order, one page at a time of about 54 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in złoty (PLN), price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free, else null). Prices are the online prices, or those of the browser's store when one is chosen. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Poland product. A search that matches nothing returns an empty list. Texts are in Polish.

- Site: leroymerlin.pl
- Address: `reduck/leroymerlin.pl/search-products`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/search-products
```

## Input

- `query` (string, required): Free-text search, for example wiertarka.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, lowest price first or highest price first.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: PLN.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional): Sort order the page applied.
- `total_results` (integer | null, optional): Result count the site shows, capped at 10000.

## FAQ

### What does "Search Leroy Merlin Poland products" do?

Search leroymerlin.pl by free-text query, with the site's sort order, one page at a time of about 54 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in złoty (PLN), price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free, else null). Prices are the online prices, or those of the browser's store when one is chosen. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Poland product. A search that matches nothing returns an empty list. Texts are in Polish.

### How do I automatically search Leroy Merlin Poland products on leroymerlin.pl?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/search-products

### Is there a leroymerlin.pl API to search Leroy Merlin Poland products?

You do not need one. "Search Leroy Merlin Poland products" drives the real leroymerlin.pl pages in a browser, so it works whether or not leroymerlin.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, sort, items, query, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to leroymerlin.pl?

No. It only uses pages of leroymerlin.pl that are reachable without signing in.

### Does it change anything on leroymerlin.pl, or only read data?

It only reads. It looks things up on leroymerlin.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.pl/search-products
