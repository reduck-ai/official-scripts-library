# Search cyfrowe.pl products

Automatically search cyfrowe.pl products on cyfrowe.pl. Search cyfrowe.pl, the Polish camera and video shop, by free text, with the site's sort, price range and filters (category, brand, store stock, label). Returns one page of up to 20 products as the page shows them: product code, link, name, price in złoty without a promo code, the promo code with the price it gives (coupon), the price before the discount, the lowest price of the last 30 days, picture, rating in stars, review count, stock line, delivery line with its lowest cost (0 when free), promotions, key attributes and variants. New and second-hand items come together: condition gives the word of the name that says an item is second-hand. Also returns the number of results (the site counts at most 1000), the page count and the filters of the results, whose values can be passed back. A search with no match returns an empty list; a page past the last one, or a filter the site does not offer for the search, is refused with an error. The site names no delivery place, so the search takes none. Texts are in Polish.

- Site: cyfrowe.pl
- Address: `reduck/cyfrowe.pl/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyfrowe.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/search-products
```

## Input

- `query` (string, required): Free text, or a product code.
- `page` (integer, optional): Page of 20 results. has_next_page says when to stop.
- `sort` (string, optional): Relevance (the site's default), cheapest, most expensive, A to Z, Z to A, best sellers, newest.
- `filters` (array, optional): Filters as group:value, from filters of an earlier call for the same query, e.g. "producer:Canon", "product_main_taxon_code:2-11", "label:Wyprzedaż". Values of one group are alternatives.
- `price_max` (number, optional): In złoty.
- `price_min` (number, optional): In złoty.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort` (string | null, optional)

## FAQ

### What does "Search cyfrowe.pl products" do?

Search cyfrowe.pl, the Polish camera and video shop, by free text, with the site's sort, price range and filters (category, brand, store stock, label). Returns one page of up to 20 products as the page shows them: product code, link, name, price in złoty without a promo code, the promo code with the price it gives (coupon), the price before the discount, the lowest price of the last 30 days, picture, rating in stars, review count, stock line, delivery line with its lowest cost (0 when free), promotions, key attributes and variants. New and second-hand items come together: condition gives the word of the name that says an item is second-hand. Also returns the number of results (the site counts at most 1000), the page count and the filters of the results, whose values can be passed back. A search with no match returns an empty list; a page past the last one, or a filter the site does not offer for the search, is refused with an error. The site names no delivery place, so the search takes none. Texts are in Polish.

### How do I automatically search cyfrowe.pl products on cyfrowe.pl?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/search-products

### Is there a cyfrowe.pl API to search cyfrowe.pl products?

You do not need one. "Search cyfrowe.pl products" drives the real cyfrowe.pl pages in a browser, so it works whether or not cyfrowe.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, sort, items, query, filters, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to cyfrowe.pl?

No. It only uses pages of cyfrowe.pl that are reachable without signing in.

### Does it change anything on cyfrowe.pl, or only read data?

It only reads. It looks things up on cyfrowe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyfrowe.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyfrowe.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyfrowe.pl/search-products
