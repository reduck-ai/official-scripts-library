# Search Jumia Nigeria products

Automatically search Jumia Nigeria products on jumia.com.ng. Search Jumia Nigeria (jumia.com.ng) by free-text query, with Jumia's own filters: category, brand, price range in naira, minimum discount, minimum rating, Jumia Express only, and its sort orders. Returns one page of 40 results: query, page, url, currency, has_next_page and items (sku, url, name, brand, price, list_price, discount, currency, images, availability, rating, review_count, sponsored, jumia_express, campaign badge, coupon, categories). Prices are in naira (NGN). availability is the card's stock line ("Low Stock") when it shows one. Delivery and shipping price are not on the result cards: Get Jumia Nigeria product gives them. A search with no match returns an empty list; has_next_page is false on the last page.

- Site: jumia.com.ng
- Address: `reduck/jumia.com.ng/search-products`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jumia.com.ng/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Jumia's search box.
- `page` (integer, optional): Results page, 40 products a page.
- `sort` (string, optional): Sort order. Omit for Jumia's default (popularity).
- `brand` (string, optional): A brand slug from Jumia's links, for example apple, samsung, tecno.
- `category` (string, optional): A category slug from Jumia's links, for example phones-tablets, computing, electronics, home-office.
- `max_price` (number, optional): Highest price in naira.
- `min_price` (number, optional): Lowest price in naira.
- `min_rating` (integer, optional): Keep products rated at least this many stars.
- `min_discount` (integer, optional): Keep products with at least this discount, in percent.
- `jumia_express` (boolean, optional): Keep Jumia Express products only.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search Jumia Nigeria products" do?

Search Jumia Nigeria (jumia.com.ng) by free-text query, with Jumia's own filters: category, brand, price range in naira, minimum discount, minimum rating, Jumia Express only, and its sort orders. Returns one page of 40 results: query, page, url, currency, has_next_page and items (sku, url, name, brand, price, list_price, discount, currency, images, availability, rating, review_count, sponsored, jumia_express, campaign badge, coupon, categories). Prices are in naira (NGN). availability is the card's stock line ("Low Stock") when it shows one. Delivery and shipping price are not on the result cards: Get Jumia Nigeria product gives them. A search with no match returns an empty list; has_next_page is false on the last page.

### How do I automatically search Jumia Nigeria products on jumia.com.ng?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/search-products

### Is there a jumia.com.ng API to search Jumia Nigeria products?

You do not need one. "Search Jumia Nigeria products" drives the real jumia.com.ng pages in a browser, so it works whether or not jumia.com.ng offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, category, max_price, min_price, min_rating, min_discount, jumia_express.

### What does it return?

It returns url, page, items, query, currency, has_next_page.

### Do I need to be logged in to jumia.com.ng?

No. It only uses pages of jumia.com.ng that are reachable without signing in.

### Does it change anything on jumia.com.ng, or only read data?

It only reads. It looks things up on jumia.com.ng and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jumia.com.ng/search-products
