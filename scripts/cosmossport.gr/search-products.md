# Search Cosmos Sport products

Automatically search Cosmos Sport products on cosmossport.gr. Search the Greek sports shop Cosmos Sport (cosmossport.gr) by free text or product code, with the site's own sort orders, price range and filters (category, type, size, gender, brand, sport, colour…). Returns one page of results in items: id, url, name, brand, price, the reference price and discount the card shows, pictures, labels (for example SALE or LAST SIZE), number of colours and the sizes on sale, with the total and has_next_page. Set include_filters to get the filters of this search, whose values filters takes. A search with no match, or a page past the last one, returns no items. Result cards show no stock line, rating, offer or delivery, so these fields (coupon included) are null: Get Cosmos Sport product gives them. Prices are in euros, for the shop's delivery in Greece.

- Site: cosmossport.gr
- Address: `reduck/cosmossport.gr/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cosmossport.gr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/search-products
```

## Input

- `query` (string, required): Free-text search, in Greek or English, or a product code (9000072182_1597).
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: position:desc (relevance, the default), date_add:desc (new arrivals), price:asc, price:desc, score:desc (most popular), discount:desc (largest discount first), discount:asc.
- `filters` (array, optional): Filters as group:value, for example "brand:nike", taken from filters of the same search in the same language (run it with include_filters). Values of one group are alternatives; different groups all apply. A filter the search does not offer is refused.
- `language` (string, optional): Language of the site: Greek (el) or English (en). Filter values differ between the two.
- `page_size` (integer, optional): Products per page, as the site offers them.
- `price_max` (integer, optional): Maximum price, in euros.
- `price_min` (integer, optional): Minimum price, in euros.
- `include_filters` (boolean, optional): Also return the filters that the site offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches or the page is past the last one.
- `query` (string, required)
- `total` (integer, required): Number of products the site counts for this search.
- `has_next_page` (boolean, required)
- `pages` (integer, optional): Number of result pages. 0 when nothing matches.
- `filters` (array, optional): The filters the site offers for this search. Only with include_filters.

## FAQ

### What does "Search Cosmos Sport products" do?

Search the Greek sports shop Cosmos Sport (cosmossport.gr) by free text or product code, with the site's own sort orders, price range and filters (category, type, size, gender, brand, sport, colour…). Returns one page of results in items: id, url, name, brand, price, the reference price and discount the card shows, pictures, labels (for example SALE or LAST SIZE), number of colours and the sizes on sale, with the total and has_next_page. Set include_filters to get the filters of this search, whose values filters takes. A search with no match, or a page past the last one, returns no items. Result cards show no stock line, rating, offer or delivery, so these fields (coupon included) are null: Get Cosmos Sport product gives them. Prices are in euros, for the shop's delivery in Greece.

### How do I automatically search Cosmos Sport products on cosmossport.gr?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/search-products

### Is there a cosmossport.gr API to search Cosmos Sport products?

You do not need one. "Search Cosmos Sport products" drives the real cosmossport.gr pages in a browser, so it works whether or not cosmossport.gr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, language, page_size, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, pages, query, total, filters, has_next_page.

### Do I need to be logged in to cosmossport.gr?

No. It only uses pages of cosmossport.gr that are reachable without signing in.

### Does it change anything on cosmossport.gr, or only read data?

It only reads. It looks things up on cosmossport.gr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cosmossport.gr/search-products
