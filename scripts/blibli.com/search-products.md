# Search Blibli products

Automatically search Blibli products on blibli.com. Search Blibli (Indonesia) by free-text query, with its sort order, one page of 40 results at a time. Returns query, page, total_results, has_next_page, currency (IDR) and items: id (the SKU that Search Blibli products and Get a Blibli product take), url, name, price as the card shows it (a special price that Blibli applies by itself, shown with a voucher mark, replaces the sale price: special_price_applied says so), sale_price, list_price, discount_percent, images, rating, review_count, sold_count, status, seller, seller_location, campaign and labels. Prices are in Indonesian rupiah. An empty list means Blibli found nothing for the query.

- Site: blibli.com
- Address: `reduck/blibli.com/search-products`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blibli.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blibli.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 40 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order as Blibli names it: relevance (Relevansi), terlaris (best sellers), cheapest (Termurah), expensive (Termahal), popular (Terpopuler), newest (Terbaru).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Blibli products" do?

Search Blibli (Indonesia) by free-text query, with its sort order, one page of 40 results at a time. Returns query, page, total_results, has_next_page, currency (IDR) and items: id (the SKU that Search Blibli products and Get a Blibli product take), url, name, price as the card shows it (a special price that Blibli applies by itself, shown with a voucher mark, replaces the sale price: special_price_applied says so), sale_price, list_price, discount_percent, images, rating, review_count, sold_count, status, seller, seller_location, campaign and labels. Prices are in Indonesian rupiah. An empty list means Blibli found nothing for the query.

### How do I automatically search Blibli products on blibli.com?

Ask an AI agent connected to Reduck to run reduck/blibli.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/search-products

### Is there a blibli.com API to search Blibli products?

You do not need one. "Search Blibli products" drives the real blibli.com pages in a browser, so it works whether or not blibli.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to blibli.com?

No. It only uses pages of blibli.com that are reachable without signing in.

### Does it change anything on blibli.com, or only read data?

It only reads. It looks things up on blibli.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blibli.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blibli.com/search-products
