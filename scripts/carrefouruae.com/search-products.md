# Search Carrefour UAE products

Automatically search Carrefour UAE products on carrefouruae.com. Search Carrefour UAE (carrefouruae.com) by free-text query, one page of 28 results at a time, with the site's sort orders and filters (delivery type, fulfilled by Carrefour, today's deals, brand, origin, price, seller type and the product's own attributes). Returns the total results and pages, has_next_page, the filters and sorts the search offers (pass a filter's value back in filters), and for each product its id, link, name, price in dirhams with the struck-through price, coupon (a voucher code, a saving for SHARE members, an offer on several items), discount label, unit price and size lines, images, availability (the card's stock line, else its delivery line), delivery line, the delivery place, rating and review count, badges, seller and whether it is sponsored. A search with no match returns an empty list. Prices and delivery are for the store's default Dubai location, which ships_to names.

- Site: carrefouruae.com
- Address: `reduck/carrefouruae.com/search-products`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefouruae.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "milk".
- `page` (integer, optional): Page of results, from 1.
- `sort` (string, optional): A sort value from sorts, e.g. relevance, price_asc, price_desc. Omit for the site's default (relevance).
- `filters` (array, optional): Filter values as the filters of a search return them, "<filter>:<value>", e.g. "deal:true", "brand_name:'Almarai'", "deliveryType:sdd". Several values of one filter are combined as the site does.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `url` (string, optional)
- `sort` (string | null, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Carrefour UAE products" do?

Search Carrefour UAE (carrefouruae.com) by free-text query, one page of 28 results at a time, with the site's sort orders and filters (delivery type, fulfilled by Carrefour, today's deals, brand, origin, price, seller type and the product's own attributes). Returns the total results and pages, has_next_page, the filters and sorts the search offers (pass a filter's value back in filters), and for each product its id, link, name, price in dirhams with the struck-through price, coupon (a voucher code, a saving for SHARE members, an offer on several items), discount label, unit price and size lines, images, availability (the card's stock line, else its delivery line), delivery line, the delivery place, rating and review count, badges, seller and whether it is sponsored. A search with no match returns an empty list. Prices and delivery are for the store's default Dubai location, which ships_to names.

### How do I automatically search Carrefour UAE products on carrefouruae.com?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/search-products

### Is there a carrefouruae.com API to search Carrefour UAE products?

You do not need one. "Search Carrefour UAE products" drives the real carrefouruae.com pages in a browser, so it works whether or not carrefouruae.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, sort, items, query, sorts, filters, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to carrefouruae.com?

No. It only uses pages of carrefouruae.com that are reachable without signing in.

### Does it change anything on carrefouruae.com, or only read data?

It only reads. It looks things up on carrefouruae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefouruae.com/search-products
