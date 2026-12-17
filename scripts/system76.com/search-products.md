# Search System76 products

Automatically search System76 products on system76.com. Search the products of the System76 US store by free-text query, with the sort orders the store offers, one page of results at a time. Returns the product count the store shows, the page, whether a next page exists, and the items in page order, each with the store's product id, name, link, picture, USD price, the price before discount when the card shows one, and the card's labels. A query with no match returns an empty items list and total_results 0.

- Site: system76.com
- Address: `reduck/system76.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `sort` (string, optional): Sort order of the store: relevance (default), featured, newest, bestselling, alphaasc (A to Z), alphadesc (Z to A), avgcustomerreview, priceasc, pricedesc.
- `max_price` (number, optional): Maximum price in US dollars (the store's advanced search price range).
- `min_price` (number, optional): Minimum price in US dollars (the store's advanced search price range).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products of the page in page order. Empty when nothing matches.
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The product count the store shows for the query.

## FAQ

### What does "Search System76 products" do?

Search the products of the System76 US store by free-text query, with the sort orders the store offers, one page of results at a time. Returns the product count the store shows, the page, whether a next page exists, and the items in page order, each with the store's product id, name, link, picture, USD price, the price before discount when the card shows one, and the card's labels. A query with no match returns an empty items list and total_results 0.

### How do I automatically search System76 products on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/search-products

### Is there a system76.com API to search System76 products?

You do not need one. "Search System76 products" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, max_price, min_price.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It only reads. It looks things up on system76.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/search-products
