# Search adidas products

Automatically search adidas products on adidas.com. Search the adidas US store (adidas.com/us) by free-text query, with the adidas sort orders, a price range in US dollars and the filters of the search page (gender, size, color, sport, collection and more). Returns one page of 48 results: total_results, total_pages, has_next_page, the currency (USD), the filters with their values and counts, and items (product_id, name, subtitle, url, images, price, list_price, discount_percent, sold_out, rating, review_count, badges, color_variations). list_price is the original price when the item is on sale. adidas shows its general catalogue for a query that matches nothing, and the result says so only through search_pass. A page past the last one is refused with an error that gives the number of pages.

- Site: adidas.com
- Address: `reduck/adidas.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adidas.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adidas.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results each. total_pages in the result says how far adidas goes.
- `sort` (string, optional): Sort order: relevance (the adidas default), price_asc, price_desc, newest, top_sellers.
- `filters` (object, optional): Filters of the search page, as filter id to values, both as the filters of a Search adidas products result give them, for example {"multi_age_gender": ["women"], "size": ["8"], "searchcolor": ["black"]}. Several values of one filter are alternatives.
- `price_max` (integer, optional): Maximum price in US dollars.
- `price_min` (integer, optional): Minimum price in US dollars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required): The currency of every price: USD.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `sort` (string | null, optional): The sort adidas applied, as adidas names it; null for relevance.
- `search_pass` (string | null, optional): How adidas matched the query, as adidas names it.
- `searched_term` (string | null, optional): The term adidas searched for.
- `selected_filters` (array, optional)

## FAQ

### What does "Search adidas products" do?

Search the adidas US store (adidas.com/us) by free-text query, with the adidas sort orders, a price range in US dollars and the filters of the search page (gender, size, color, sport, collection and more). Returns one page of 48 results: total_results, total_pages, has_next_page, the currency (USD), the filters with their values and counts, and items (product_id, name, subtitle, url, images, price, list_price, discount_percent, sold_out, rating, review_count, badges, color_variations). list_price is the original price when the item is on sale. adidas shows its general catalogue for a query that matches nothing, and the result says so only through search_pass. A page past the last one is refused with an error that gives the number of pages.

### How do I automatically search adidas products on adidas.com?

Ask an AI agent connected to Reduck to run reduck/adidas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.com/search-products

### Is there a adidas.com API to search adidas products?

You do not need one. "Search adidas products" drives the real adidas.com pages in a browser, so it works whether or not adidas.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, price_max, price_min.

### What does it return?

It returns url, page, sort, items, query, filters, currency, search_pass, total_pages, has_next_page, searched_term, total_results, selected_filters.

### Do I need to be logged in to adidas.com?

No. It only uses pages of adidas.com that are reachable without signing in.

### Does it change anything on adidas.com, or only read data?

It only reads. It looks things up on adidas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adidas.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adidas.com/search-products
