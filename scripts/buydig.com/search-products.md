# Search BuyDig products

Automatically search BuyDig products on buydig.com. Search BuyDig.com by keyword, with the site's sort (featured, best sellers, lowest price, highest price, most reviewed), its page size (20, 50 or 100) and a page number. Returns one page of results in items: SKU, URL, title, brand, category, picture, price, the struck-through price and the saving when the site shows them, and the rating and review count of the card; plus the total and has_next_page. A search with no match returns no items. The site's left-column filters are not arguments of this version.

- Site: buydig.com
- Address: `reduck/buydig.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/search-products
```

## Input

- `query` (string, required): Free-text search, such as sony headphones.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): relevancy (Featured, the default), popularity (Best Sellers), lowprice (Lowest Price), highprice (Highest Price), reviewtotal (Most Reviewed).
- `limit` (integer, optional)

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string, optional)
- `limit` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search BuyDig products" do?

Search BuyDig.com by keyword, with the site's sort (featured, best sellers, lowest price, highest price, most reviewed), its page size (20, 50 or 100) and a page number. Returns one page of results in items: SKU, URL, title, brand, category, picture, price, the struck-through price and the saving when the site shows them, and the rating and review count of the card; plus the total and has_next_page. A search with no match returns no items. The site's left-column filters are not arguments of this version.

### How do I automatically search BuyDig products on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/search-products

### Is there a buydig.com API to search BuyDig products?

You do not need one. "Search BuyDig products" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit.

### What does it return?

It returns url, page, sort, items, limit, query, currency, has_next_page, total_results.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It only reads. It looks things up on buydig.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/search-products
