# Search Acer US store products

Automatically search Acer US store products on acer.com. Search the products of the Acer US store (store.acer.com/en-us, the shop of acer.com) by free-text query, with the store's sort (price ascending or descending, best sellers, most viewed, new) and its filters (product series, price, processor, graphics, screen size, memory, storage, touchscreen, operating system…), given as param=value from the filters an earlier call returns. Returns one page of page_size results in items (product id, part number, name, URL, pictures, price and regular price with the text the page shows, discount label, stock, average rating and review count, main specifications, offers shown with the product, the shipping line that a few products have), the total count, has_next_page and the filters offered for this search with their counts. The store shows no coupon or condition: these are null. A query with one match returns that product, with no filters. A query with no match returns items empty.

- Site: acer.com
- Address: `reduck/acer.com/search-products`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page; has_next_page says when to stop.
- `sort` (string, optional): Sort order the store offers. Omit for the store's default (relevance).
- `filters` (array, optional): Filters as param=value, from the filters of an earlier call (for example product_series=766).
- `page_size` (integer, optional): Products per page, as the store's Show menu offers.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "Search Acer US store products" do?

Search the products of the Acer US store (store.acer.com/en-us, the shop of acer.com) by free-text query, with the store's sort (price ascending or descending, best sellers, most viewed, new) and its filters (product series, price, processor, graphics, screen size, memory, storage, touchscreen, operating system…), given as param=value from the filters an earlier call returns. Returns one page of page_size results in items (product id, part number, name, URL, pictures, price and regular price with the text the page shows, discount label, stock, average rating and review count, main specifications, offers shown with the product, the shipping line that a few products have), the total count, has_next_page and the filters offered for this search with their counts. The store shows no coupon or condition: these are null. A query with one match returns that product, with no filters. A query with no match returns items empty.

### How do I automatically search Acer US store products on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/search-products

### Is there a acer.com API to search Acer US store products?

You do not need one. "Search Acer US store products" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, page_size.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/search-products
