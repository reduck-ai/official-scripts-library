# Search DHgate products

Automatically search DHgate products on dhgate.com. Search DHgate by free-text query, with the site's own filters (category, free shipping, 4 stars and up, local shipping, buyers' picks, free samples, customizable, price range) and sort (best match, bestselling, price, newest, customer review). Returns one page of about 40 results plus the sponsored ones DHgate mixes in: each item's item code, title, URL, image, price or price range and the price before a discount (numbers and DHgate's labels), discount, unit and minimum order, rating, review count, units sold, sponsored, free shipping and local warehouse flags, coupons and seller. Also returns the total count, has_next_page, the spelling DHgate used when it corrected the query, and the categories of the results, whose ids go back in category. An empty items list means nothing matched. Prices are in the currency the store shows the browser (USD in the US, EUR in much of Europe), given as currency.

- Site: dhgate.com
- Address: `reduck/dhgate.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dhgate.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dhgate.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best_match (DHgate's default), bestselling, price_asc, price_desc, newest (recently listed), customer_review.
- `category` (string, optional): A DHgate category id to search in, from categories of an earlier call (e.g. 105012002 for Smart Watches).
- `price_max` (number, optional): Maximum price, in the currency the store shows (currency of an earlier call).
- `price_min` (number, optional): Minimum price, in the currency the store shows (currency of an earlier call).
- `rating_4_up` (boolean, optional)
- `buyers_picks` (boolean, optional)
- `customizable` (boolean, optional)
- `free_samples` (boolean, optional)
- `free_shipping` (boolean, optional)
- `local_shipping` (boolean, optional): Only products that ship from a warehouse in the US.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price of this result, as the store shows it.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of results DHgate counts for the search.
- `categories` (array, optional)
- `corrected_query` (string | null, optional): The query DHgate searched instead, when it corrected it.

## FAQ

### What does "Search DHgate products" do?

Search DHgate by free-text query, with the site's own filters (category, free shipping, 4 stars and up, local shipping, buyers' picks, free samples, customizable, price range) and sort (best match, bestselling, price, newest, customer review). Returns one page of about 40 results plus the sponsored ones DHgate mixes in: each item's item code, title, URL, image, price or price range and the price before a discount (numbers and DHgate's labels), discount, unit and minimum order, rating, review count, units sold, sponsored, free shipping and local warehouse flags, coupons and seller. Also returns the total count, has_next_page, the spelling DHgate used when it corrected the query, and the categories of the results, whose ids go back in category. An empty items list means nothing matched. Prices are in the currency the store shows the browser (USD in the US, EUR in much of Europe), given as currency.

### How do I automatically search DHgate products on dhgate.com?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/search-products

### Is there a dhgate.com API to search DHgate products?

You do not need one. "Search DHgate products" drives the real dhgate.com pages in a browser, so it works whether or not dhgate.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, category, price_max, price_min, rating_4_up, buyers_picks, customizable, free_samples, free_shipping, local_shipping.

### What does it return?

It returns url, page, items, query, currency, categories, has_next_page, total_results, corrected_query.

### Do I need to be logged in to dhgate.com?

No. It only uses pages of dhgate.com that are reachable without signing in.

### Does it change anything on dhgate.com, or only read data?

It only reads. It looks things up on dhgate.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dhgate.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dhgate.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dhgate.com/search-products
