# Search Pioneer products

Automatically search Pioneer products on pioneerelectronics.com. Search the products of the Pioneer Electronics USA store (usa.pioneer) by query, with the store's sort, price range and category filters, one page of 12 at a time. Returns each product's handle, title, subtitle, URL, image, price, compare-at price, labels, rating and review count. Pass next_cursor back as cursor for the next page; it is null on the last page.

- Site: pioneerelectronics.com
- Address: `reduck/pioneerelectronics.com/search-products`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pioneerelectronics.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/search-products
```

## Input

- `query` (string, required): The words to search, as typed in the store's search box.
- `sort` (string, optional): The order of the results, as the store's sort menu names it.
- `cursor` (integer, optional): next_cursor of the previous call; 1 or omit for the first page. The store shows 12 products a page.
- `category` (string, optional): A category of the store's filter, exactly as the filter writes it, for example Tweeter or Powered Subwoofer.
- `max_price` (number, optional): Highest price in US dollars.
- `min_price` (number, optional): Lowest price in US dollars.

## Output

- `url` (string, required): The first search page that was read.
- `items` (array, required)
- `next_cursor` (integer | null, required): Pass as cursor for the next results. Null when no more results exist.

## FAQ

### What does "Search Pioneer products" do?

Search the products of the Pioneer Electronics USA store (usa.pioneer) by query, with the store's sort, price range and category filters, one page of 12 at a time. Returns each product's handle, title, subtitle, URL, image, price, compare-at price, labels, rating and review count. Pass next_cursor back as cursor for the next page; it is null on the last page.

### How do I automatically search Pioneer products on pioneerelectronics.com?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/search-products

### Is there a pioneerelectronics.com API to search Pioneer products?

You do not need one. "Search Pioneer products" drives the real pioneerelectronics.com pages in a browser, so it works whether or not pioneerelectronics.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, category, max_price, min_price.

### What does it return?

It returns url, items, next_cursor.

### Do I need to be logged in to pioneerelectronics.com?

No. It only uses pages of pioneerelectronics.com that are reachable without signing in.

### Does it change anything on pioneerelectronics.com, or only read data?

It only reads. It looks things up on pioneerelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pioneerelectronics.com/search-products
