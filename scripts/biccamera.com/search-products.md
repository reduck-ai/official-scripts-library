# Search Bic Camera products

Automatically search Bic Camera products on biccamera.com. Search biccamera.com (ビックカメラ.com) by keyword, with its sort order, category and page: one page of up to 50 results with total count, each with item id, URL, name, brand, price in yen, points, picture, rating, review count, delivery line, used-item offer line and whether it is a sponsored (PR) slot. Prices are in Japanese yen. has_next_page says when to stop. An empty list means the site found nothing. Fails with cause "blocked" when the site refuses the browser: run it again from another browser.

- Site: biccamera.com
- Address: `reduck/biccamera.com/search-products`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biccamera.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biccamera.com/search-products
```

## Input

- `query` (string, required): Keywords, in Japanese or English.
- `page` (integer, optional): Result page (50 results a page).
- `sort` (string, optional): Sort order: 02 price low to high, 03 price high to low, 09 best reviewed, 08 most reviewed, 05 fastest delivery, 04 release date, 01 newest. Omit for popularity (the default).
- `category` (string, optional): Top category to search in, by its id (e.g. 001100 PCs, 001120 cameras, 001150 home appliances). Omit for all products.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Bic Camera products" do?

Search biccamera.com (ビックカメラ.com) by keyword, with its sort order, category and page: one page of up to 50 results with total count, each with item id, URL, name, brand, price in yen, points, picture, rating, review count, delivery line, used-item offer line and whether it is a sponsored (PR) slot. Prices are in Japanese yen. has_next_page says when to stop. An empty list means the site found nothing. Fails with cause "blocked" when the site refuses the browser: run it again from another browser.

### How do I automatically search Bic Camera products on biccamera.com?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/search-products

### Is there a biccamera.com API to search Bic Camera products?

You do not need one. "Search Bic Camera products" drives the real biccamera.com pages in a browser, so it works whether or not biccamera.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, category.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to biccamera.com?

No. It only uses pages of biccamera.com that are reachable without signing in.

### Does it change anything on biccamera.com, or only read data?

It only reads. It looks things up on biccamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biccamera.com/search-products
