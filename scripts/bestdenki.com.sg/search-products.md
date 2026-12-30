# Search Best Denki Singapore products

Automatically search Best Denki Singapore products on bestdenki.com.sg. Search the products of bestdenki.com.sg (Best Denki Singapore), one page at a time: each product's URL, SKU, name, brand line, price and price before the discount in Singapore dollars, sale label, badges (express delivery, free gift), whether it is out of stock, and picture. coupon is set when the card announces a cart discount or a code; most of them show on the product page only, which get-product reads. Optional: sort, sort direction, page size and page. When the site answers a search with a category page (for example "iphone"), the products of that page are returned and url says where the browser landed. An empty list means the site said the search has no result.

- Site: bestdenki.com.sg
- Address: `reduck/bestdenki.com.sg/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestdenki.com.sg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/search-products
```

## Input

- `query` (string, required): The words to search for.
- `page` (integer, optional)
- `sort` (string, optional): Omit for the site's default order.
- `limit` (integer, optional): The page sizes the site offers.
- `direction` (string, optional)

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string, required)
- `page` (integer | null, optional)
- `query` (string, optional)
- `total` (integer | null, optional)
- `has_next` (boolean, optional)
- `empty_message` (string | null, optional)

## FAQ

### What does "Search Best Denki Singapore products" do?

Search the products of bestdenki.com.sg (Best Denki Singapore), one page at a time: each product's URL, SKU, name, brand line, price and price before the discount in Singapore dollars, sale label, badges (express delivery, free gift), whether it is out of stock, and picture. coupon is set when the card announces a cart discount or a code; most of them show on the product page only, which get-product reads. Optional: sort, sort direction, page size and page. When the site answers a search with a category page (for example "iphone"), the products of that page are returned and url says where the browser landed. An empty list means the site said the search has no result.

### How do I automatically search Best Denki Singapore products on bestdenki.com.sg?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/search-products

### Is there a bestdenki.com.sg API to search Best Denki Singapore products?

You do not need one. "Search Best Denki Singapore products" drives the real bestdenki.com.sg pages in a browser, so it works whether or not bestdenki.com.sg offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, direction.

### What does it return?

It returns url, page, items, query, total, currency, has_next, empty_message.

### Do I need to be logged in to bestdenki.com.sg?

No. It only uses pages of bestdenki.com.sg that are reachable without signing in.

### Does it change anything on bestdenki.com.sg, or only read data?

It only reads. It looks things up on bestdenki.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestdenki.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestdenki.com.sg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestdenki.com.sg/search-products
