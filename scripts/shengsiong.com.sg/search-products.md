# Search Sheng Siong products

Automatically search Sheng Siong products on shengsiong.com.sg. Searches the products of Sheng Siong online (shengsiong.com.sg), 25 per page, with the site's filters (category, brand, price range, dietary, origin, tags, promotion type) and sorts. Returns the products with price, price before the discount, promotion rules, unit price and stock, and the filter groups of the search with the product count of each value.

- Site: shengsiong.com.sg
- Address: `reduck/shengsiong.com.sg/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shengsiong.com.sg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/search-products
```

## Input

- `query` (string, required): The words to search for, e.g. "milk".
- `sort` (string, optional): The sort of the site. Without it, the site sorts by relevance.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page of 25 products.
- `filters` (array, optional): Filters of the site, each as group:value, e.g. "brands:farm-fresh" or "prices:0-35". The groups and their values are in `filters` of a previous result. Values of one group are alternatives; different groups all apply.
- `category` (string, optional): The slug of a category from the `categories` group of `filters`, e.g. "carton-deals-savings". With a category, that group lists its subcategories, which this arg also takes.

## Output

- `url` (string, optional)
- `page` (integer, optional)
- `items` (array, optional): The products of this page, in the order of the site.
- `query` (string, optional)
- `total` (integer, optional): The number of products that match, all pages.
- `filters` (array, optional): The filter groups the site offers for this search, with the product count of each value. Empty when nothing matches.
- `page_count` (integer, optional)
- `next_cursor` (string | null, optional): Null on the last page.

## FAQ

### What does "Search Sheng Siong products" do?

Searches the products of Sheng Siong online (shengsiong.com.sg), 25 per page, with the site's filters (category, brand, price range, dietary, origin, tags, promotion type) and sorts. Returns the products with price, price before the discount, promotion rules, unit price and stock, and the filter groups of the search with the product count of each value.

### How do I automatically search Sheng Siong products on shengsiong.com.sg?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/search-products

### Is there a shengsiong.com.sg API to search Sheng Siong products?

You do not need one. "Search Sheng Siong products" drives the real shengsiong.com.sg pages in a browser, so it works whether or not shengsiong.com.sg offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, filters, category.

### What does it return?

It returns url, page, items, query, total, filters, page_count, next_cursor.

### Do I need to be logged in to shengsiong.com.sg?

No. It only uses pages of shengsiong.com.sg that are reachable without signing in.

### Does it change anything on shengsiong.com.sg, or only read data?

It only reads. It looks things up on shengsiong.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shengsiong.com.sg/search-products
