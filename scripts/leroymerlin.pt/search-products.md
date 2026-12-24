# Search Leroy Merlin Portugal products

Automatically search Leroy Merlin Portugal products on leroymerlin.pt. Search leroymerlin.pt by free-text query, with the site's sort order, one page at a time of about 48 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in euros, price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free, else null). Prices are the online prices, or those of the browser's store when the site picks one. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Portugal product. A search that matches nothing returns an empty list. Texts are in Portuguese.

- Site: leroymerlin.pt
- Address: `reduck/leroymerlin.pt/search-products`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.pt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/search-products
```

## Input

- `query` (string, required): Free-text search, for example berbequim.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string, optional): Sort order of the site: relevance, lowest price first or highest price first.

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

### What does "Search Leroy Merlin Portugal products" do?

Search leroymerlin.pt by free-text query, with the site's sort order, one page at a time of about 48 products. Returns the page number, the page count, has_next_page, the result count the site shows (it stops counting at 10000), and for each product its reference, offer id, name, brand, link, price and struck-through price in euros, price per unit, discount and other badges, price note, rating, review count, seller, picture, condition, its lines about pickup and delivery, and shipping price (0 when the card says delivery is free, else null). Prices are the online prices, or those of the browser's store when the site picks one. Stop paging when has_next_page is false. Pass the link to Get Leroy Merlin Portugal product. A search that matches nothing returns an empty list. Texts are in Portuguese.

### How do I automatically search Leroy Merlin Portugal products on leroymerlin.pt?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/search-products

### Is there a leroymerlin.pt API to search Leroy Merlin Portugal products?

You do not need one. "Search Leroy Merlin Portugal products" drives the real leroymerlin.pt pages in a browser, so it works whether or not leroymerlin.pt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns page, sort, items, query, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to leroymerlin.pt?

No. It only uses pages of leroymerlin.pt that are reachable without signing in.

### Does it change anything on leroymerlin.pt, or only read data?

It only reads. It looks things up on leroymerlin.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.pt/search-products
