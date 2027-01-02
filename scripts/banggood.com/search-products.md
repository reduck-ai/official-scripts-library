# Search Banggood products

Automatically search Banggood products on banggood.com. Search Banggood by free-text query, with its own sort (popular, newest, most reviews, price up or down), a category from the ones Banggood suggests for the query, a price range, and the country to ship to (country, e.g. HU). Returns one page of up to 60 results: each product's id, name, URL, image, price and price before discount (numbers and Banggood's labels), discount label, coupon label (New User Bonus: the price already counts it), rating and review count, free shipping label, currency and ship-from warehouse, plus the place the results are for, the categories Banggood offers for the query (id to pass back as category, with its result count) and has_next_page. A query with no match returns an empty list. Prices and the price range are in US dollars. A country Banggood does not have is refused with an error.

- Site: banggood.com
- Address: `reduck/banggood.com/search-products`
- Updated: 2027-01-02 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 60 results a page; has_next_page says when to stop.
- `sort` (string, optional): Banggood's sort: popular (its default), newest, most-reviews, price-asc or price-desc.
- `country` (string, optional): The country to deliver to, as a two-letter code (HU, GB, US), as Banggood's "Ship to" picker sets it: the products, prices and free shipping are for it. Omit for the country Banggood picks from the browser's address; ships_to says which.
- `category` (string, optional): Keep one category, by its id from categories of an earlier call with the same query.
- `price_max` (integer, optional): Maximum price, in whole US dollars.
- `price_min` (integer, optional): Minimum price, in whole US dollars.

## Output

- `url` (string, required): The Banggood search page read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `categories` (array, required): The categories Banggood offers for the query.
- `has_next_page` (boolean, required)
- `currency` (string | null, optional): ISO 4217 code of the prices, read from the price symbol.
- `ships_to` (string | null, optional): The country Banggood shows the results for, e.g. "Hungary".
- `page_count` (integer | null, optional): Number of result pages Banggood states.

## FAQ

### What does "Search Banggood products" do?

Search Banggood by free-text query, with its own sort (popular, newest, most reviews, price up or down), a category from the ones Banggood suggests for the query, a price range, and the country to ship to (country, e.g. HU). Returns one page of up to 60 results: each product's id, name, URL, image, price and price before discount (numbers and Banggood's labels), discount label, coupon label (New User Bonus: the price already counts it), rating and review count, free shipping label, currency and ship-from warehouse, plus the place the results are for, the categories Banggood offers for the query (id to pass back as category, with its result count) and has_next_page. A query with no match returns an empty list. Prices and the price range are in US dollars. A country Banggood does not have is refused with an error.

### How do I automatically search Banggood products on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/search-products

### Is there a banggood.com API to search Banggood products?

You do not need one. "Search Banggood products" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, category, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, ships_to, categories, page_count, has_next_page.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/search-products
