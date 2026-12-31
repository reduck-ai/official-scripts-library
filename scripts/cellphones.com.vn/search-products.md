# Search CellphoneS products

Automatically search CellphoneS products on cellphones.com.vn. Search cellphones.com.vn (CellphoneS, Vietnam) by free text, with the site's own sort and result categories. Returns one page of 20 results with the total count and has_next_page. Each result gives its name, link (which Get CellphoneS product takes), price and price before the discount in Vietnamese dong, picture, stock or delivery line, promotion, and coupon: what members (Smember, students) pay less, in the site's words. A used phone is a product of its own, with its condition. Prices and stock are for one province, Hồ Chí Minh unless province names another; ships_to is the province as the site names it. price is null when the site asks to contact it for the price. The site shows no rating and no delivery price in its results: Get CellphoneS product gives the rating. A search with no match returns an empty list.

- Site: cellphones.com.vn
- Address: `reduck/cellphones.com.vn/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cellphones.com.vn/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "iphone 16".
- `page` (integer, optional): Result page, 20 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Liên quan nhất), price_asc (Giá Thấp - Cao) or price_desc (Giá Cao - Thấp).
- `province` (string, optional): Province to show prices and stock for, as the site's picker names it. Default Hồ Chí Minh.
- `category_id` (integer, optional): Keep the results of one category, by its category_id from categories of the same search without category_id.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in page order. Empty when nothing matches.
- `query` (string, required)
- `categories` (array, required): The categories the site offers to narrow this search. Empty when it offers none.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the site says it found.

## FAQ

### What does "Search CellphoneS products" do?

Search cellphones.com.vn (CellphoneS, Vietnam) by free text, with the site's own sort and result categories. Returns one page of 20 results with the total count and has_next_page. Each result gives its name, link (which Get CellphoneS product takes), price and price before the discount in Vietnamese dong, picture, stock or delivery line, promotion, and coupon: what members (Smember, students) pay less, in the site's words. A used phone is a product of its own, with its condition. Prices and stock are for one province, Hồ Chí Minh unless province names another; ships_to is the province as the site names it. price is null when the site asks to contact it for the price. The site shows no rating and no delivery price in its results: Get CellphoneS product gives the rating. A search with no match returns an empty list.

### How do I automatically search CellphoneS products on cellphones.com.vn?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/search-products

### Is there a cellphones.com.vn API to search CellphoneS products?

You do not need one. "Search CellphoneS products" drives the real cellphones.com.vn pages in a browser, so it works whether or not cellphones.com.vn offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, province, category_id.

### What does it return?

It returns url, page, items, query, categories, has_next_page, total_results.

### Do I need to be logged in to cellphones.com.vn?

No. It only uses pages of cellphones.com.vn that are reachable without signing in.

### Does it change anything on cellphones.com.vn, or only read data?

It only reads. It looks things up on cellphones.com.vn and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cellphones.com.vn/search-products
