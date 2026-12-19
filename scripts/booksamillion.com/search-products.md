# Search Books-A-Million products

Automatically search Books-A-Million products on booksamillion.com. Search Books-A-Million (booksamillion.com) by free text, with its sort order and price range, one page of 20 results at a time. Each result has its ISBN or item id, name, URL, format (Hardcover, Paperback, Vinyl…), authors, price and the struck-through retail price when shown, the savings badge (for example "Save 15%"), picture, online stock line as the card writes it ("Online: In Stock", "Online: Unavailable") with its note ("Usually ships in 2-4 weeks"), rating out of 5 and rating count, and release month. Returns the total count of results the site states. The site answers searches that match nothing with loosely related products, so the list is rarely empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: booksamillion.com
- Address: `reduck/booksamillion.com/search-products`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booksamillion.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (default), bestseller, release_date, our_price_asc (price low to high), our_price_desc (price high to low).
- `price_max` (number, optional): Maximum price in US dollars.
- `price_min` (number, optional): Minimum price in US dollars.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Books-A-Million products" do?

Search Books-A-Million (booksamillion.com) by free text, with its sort order and price range, one page of 20 results at a time. Each result has its ISBN or item id, name, URL, format (Hardcover, Paperback, Vinyl…), authors, price and the struck-through retail price when shown, the savings badge (for example "Save 15%"), picture, online stock line as the card writes it ("Online: In Stock", "Online: Unavailable") with its note ("Usually ships in 2-4 weeks"), rating out of 5 and rating count, and release month. Returns the total count of results the site states. The site answers searches that match nothing with loosely related products, so the list is rarely empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Books-A-Million products on booksamillion.com?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/search-products

### Is there a booksamillion.com API to search Books-A-Million products?

You do not need one. "Search Books-A-Million products" drives the real booksamillion.com pages in a browser, so it works whether or not booksamillion.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to booksamillion.com?

No. It only uses pages of booksamillion.com that are reachable without signing in.

### Does it change anything on booksamillion.com, or only read data?

It only reads. It looks things up on booksamillion.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booksamillion.com/search-products
