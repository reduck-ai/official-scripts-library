# Search FragranceNet products

Automatically search FragranceNet products on fragrancenet.com. Search FragranceNet.com (perfume, skincare, makeup, haircare, candles) by free text, with the store's own sort and filters. Returns one page of up to 24 results: item number, URL, name, brand, pictures, rating, review count, number of sizes, badge, the stock label ("Low Stock", "Sold Out!") and the discount line of the card ("Up to 14% OFF Retail"). The store shows no price on its result cards: price is null there, and Get FragranceNet product gives the price of every size. The store opens another page for some words: a category for "perfume", whose products are then returned, or the product itself for an item number, returned as the only item, with its price. redirect_url gives that page. filter_groups and sort_options list what the store offers for this search. An empty list means that the store found nothing, or that the page is past the last one. The store takes no postcode and no country, and names no delivery place, so ships_to is null.

- Site: fragrancenet.com
- Address: `reduck/fragrancenet.com/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fragrancenet.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/search-products
```

## Input

- `query` (string, required): What to search for: a fragrance, a brand, a kind of product, or an item number.
- `page` (integer, optional): Page of results, 24 a page. has_next_page says when to stop.
- `sort` (string, optional): rel (relevance, the default), pop (top sellers), new (new arrivals), name (brand name), review (number of reviews), rating (star rating). The store has no sort by price.
- `limit` (integer, optional): The most items to return from the page. Default: all of them.
- `filters` (array, optional): Filters by their value in filter_groups of the same search, for example s-Fragrances (department) or 1f!6R (men).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total_pages` (integer, required)
- `redirect_url` (string | null, required): The page the store opened in place of search results. Null for a search with a result page.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort_options` (array, optional)
- `filter_groups` (array, optional)

## FAQ

### What does "Search FragranceNet products" do?

Search FragranceNet.com (perfume, skincare, makeup, haircare, candles) by free text, with the store's own sort and filters. Returns one page of up to 24 results: item number, URL, name, brand, pictures, rating, review count, number of sizes, badge, the stock label ("Low Stock", "Sold Out!") and the discount line of the card ("Up to 14% OFF Retail"). The store shows no price on its result cards: price is null there, and Get FragranceNet product gives the price of every size. The store opens another page for some words: a category for "perfume", whose products are then returned, or the product itself for an item number, returned as the only item, with its price. redirect_url gives that page. filter_groups and sort_options list what the store offers for this search. An empty list means that the store found nothing, or that the page is past the last one. The store takes no postcode and no country, and names no delivery place, so ships_to is null.

### How do I automatically search FragranceNet products on fragrancenet.com?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/search-products

### Is there a fragrancenet.com API to search FragranceNet products?

You do not need one. "Search FragranceNet products" drives the real fragrancenet.com pages in a browser, so it works whether or not fragrancenet.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters.

### What does it return?

It returns url, page, items, query, total_pages, redirect_url, sort_options, filter_groups, has_next_page, total_results.

### Do I need to be logged in to fragrancenet.com?

No. It only uses pages of fragrancenet.com that are reachable without signing in.

### Does it change anything on fragrancenet.com, or only read data?

It only reads. It looks things up on fragrancenet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fragrancenet.com/search-products
