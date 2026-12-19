# Search DSW products

Automatically search DSW products on dsw.com. Search DSW (dsw.com, US) by free text and return the first page of results (up to 60, sponsored products included, in page order): each product's id, URL, name as the card writes it, brand, price and the top of a price range, struck or original price when shown, the card's price text and promotion line, picture, colors, average rating and review count, and whether it is sponsored. Prices are in US dollars. Returns the total count of results and the page count; later pages are not read yet. A search with no match returns an empty list. When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: dsw.com
- Address: `reduck/dsw.com/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dsw.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dsw.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "nike sneakers".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `total_results` (integer, required)
- `title` (string | null, optional)

## FAQ

### What does "Search DSW products" do?

Search DSW (dsw.com, US) by free text and return the first page of results (up to 60, sponsored products included, in page order): each product's id, URL, name as the card writes it, brand, price and the top of a price range, struck or original price when shown, the card's price text and promotion line, picture, colors, average rating and review count, and whether it is sponsored. Prices are in US dollars. Returns the total count of results and the page count; later pages are not read yet. A search with no match returns an empty list. When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search DSW products on dsw.com?

Ask an AI agent connected to Reduck to run reduck/dsw.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/search-products

### Is there a dsw.com API to search DSW products?

You do not need one. "Search DSW products" drives the real dsw.com pages in a browser, so it works whether or not dsw.com offers an API for this.

### What information do I need to provide?

Required: query.

### What does it return?

It returns url, page, items, query, title, currency, page_count, total_results.

### Do I need to be logged in to dsw.com?

No. It only uses pages of dsw.com that are reachable without signing in.

### Does it change anything on dsw.com, or only read data?

It only reads. It looks things up on dsw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dsw.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dsw.com/search-products
