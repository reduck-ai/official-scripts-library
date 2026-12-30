# Search Bajaao products

Automatically search Bajaao products on bajaao.com. Search Bajaao (bajaao.com, India's music instrument and audio store) by free text, with the site's sort (relevance, price low to high, price high to low), its price range in rupees and its in-stock filter. Returns one page of results as Bajaao lists them (about 12 a page): each product's handle, URL, name, brand, price and struck-through price in INR with their text, discount badges (for example "Save 47%"), picture, rating and review count. Cards show no stock or delivery line, so availability is null unless the card says the product is sold out; get-product gives the delivery estimate for a PIN code. total_results is the count Bajaao states; has_next_page is false on the last page. An empty list means Bajaao found nothing.

- Site: bajaao.com
- Address: `reduck/bajaao.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bajaao.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bajaao.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order as Bajaao offers it. Default: relevance.
- `price_max` (number, optional): Maximum price in rupees.
- `price_min` (number, optional): Minimum price in rupees.
- `in_stock_only` (boolean, optional): Keep only products in stock (Bajaao's availability filter).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Bajaao products" do?

Search Bajaao (bajaao.com, India's music instrument and audio store) by free text, with the site's sort (relevance, price low to high, price high to low), its price range in rupees and its in-stock filter. Returns one page of results as Bajaao lists them (about 12 a page): each product's handle, URL, name, brand, price and struck-through price in INR with their text, discount badges (for example "Save 47%"), picture, rating and review count. Cards show no stock or delivery line, so availability is null unless the card says the product is sold out; get-product gives the delivery estimate for a PIN code. total_results is the count Bajaao states; has_next_page is false on the last page. An empty list means Bajaao found nothing.

### How do I automatically search Bajaao products on bajaao.com?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/search-products

### Is there a bajaao.com API to search Bajaao products?

You do not need one. "Search Bajaao products" drives the real bajaao.com pages in a browser, so it works whether or not bajaao.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, in_stock_only.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to bajaao.com?

No. It only uses pages of bajaao.com that are reachable without signing in.

### Does it change anything on bajaao.com, or only read data?

It only reads. It looks things up on bajaao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bajaao.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bajaao.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bajaao.com/search-products
