# Search HSN products

Automatically search HSN products on hsn.com. Search HSN by keyword, one page of 60 results at a time, with the site's sort (featured, bestselling, customer rating, newest, price high to low, price low to high) and its department filter (store, from the stores the page offers). Returns the products in items, each with its product id, SKU, title, brand, link, picture, price and the price before a discount in USD, the discount and the badge the page shows, stock and a shipping note; the result count the page states; the departments the search covers with their counts; and whether a next page exists (pass page to continue). A search with no result returns an empty list.

- Site: hsn.com
- Address: `reduck/hsn.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/search-products
```

## Input

- `query` (string, required): Keywords or an HSN item number.
- `page` (integer, optional): Page of 60 results, from 1.
- `sort` (string, optional): The order of the site's sort menu.
- `store` (string, optional): A department id from stores of an earlier call (for example ec for Electronics). Omit for all departments.

## Output

- `items` (array, required)
- `query` (string, required)
- `stores` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional): As the page states it.

## FAQ

### What does "Search HSN products" do?

Search HSN by keyword, one page of 60 results at a time, with the site's sort (featured, bestselling, customer rating, newest, price high to low, price low to high) and its department filter (store, from the stores the page offers). Returns the products in items, each with its product id, SKU, title, brand, link, picture, price and the price before a discount in USD, the discount and the badge the page shows, stock and a shipping note; the result count the page states; the departments the search covers with their counts; and whether a next page exists (pass page to continue). A search with no result returns an empty list.

### How do I automatically search HSN products on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/search-products

### Is there a hsn.com API to search HSN products?

You do not need one. "Search HSN products" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, store.

### What does it return?

It returns url, page, items, query, stores, has_next_page, total_results.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It only reads. It looks things up on hsn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/search-products
