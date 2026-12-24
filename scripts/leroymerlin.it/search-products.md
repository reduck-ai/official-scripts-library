# Search Leroy Merlin Italy products

Automatically search Leroy Merlin Italy products on leroymerlin.it. Search leroymerlin.it by free-text query, with the site's sort order, one page at a time of about 56 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in euros, price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, shipping price (0 when the card says delivery is free, else null) and the place the page is shown for (ships_to). Pass an Italian postcode (zipCode) to search as the site shows it for that CAP: the site then picks its nearest store, whose stock lines the cards show and which ships_to names. Without it, prices are the online prices and ships_to is null. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Italy product. A search that matches nothing returns an empty list. Texts are in Italian.

- Site: leroymerlin.it
- Address: `reduck/leroymerlin.it/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.it/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/search-products
```

## Input

- `query` (string, required): Free-text search, for example trapano.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, lowest price first or highest price first.
- `zipCode` (string, optional): An Italian postcode (CAP), such as 20121. The site then shows the stock and delivery of its store nearest that CAP, which ships_to names.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price: EUR.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional): Sort order the page applied.
- `total_results` (integer | null, optional): Result count the site shows, capped at 10000.

## FAQ

### What does "Search Leroy Merlin Italy products" do?

Search leroymerlin.it by free-text query, with the site's sort order, one page at a time of about 56 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in euros, price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, shipping price (0 when the card says delivery is free, else null) and the place the page is shown for (ships_to). Pass an Italian postcode (zipCode) to search as the site shows it for that CAP: the site then picks its nearest store, whose stock lines the cards show and which ships_to names. Without it, prices are the online prices and ships_to is null. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Italy product. A search that matches nothing returns an empty list. Texts are in Italian.

### How do I automatically search Leroy Merlin Italy products on leroymerlin.it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/search-products

### Is there a leroymerlin.it API to search Leroy Merlin Italy products?

You do not need one. "Search Leroy Merlin Italy products" drives the real leroymerlin.it pages in a browser, so it works whether or not leroymerlin.it offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns page, sort, items, query, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to leroymerlin.it?

No. It only uses pages of leroymerlin.it that are reachable without signing in.

### Does it change anything on leroymerlin.it, or only read data?

It only reads. It looks things up on leroymerlin.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.it/search-products
