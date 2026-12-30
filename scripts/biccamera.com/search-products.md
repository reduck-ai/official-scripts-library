# Search Bic Camera products

Automatically search Bic Camera products on biccamera.com. Search biccamera.com (ビックカメラ.com) by keyword, with its sort order, category, reduced-price and no-longer-sold filters, page and delivery postcode: one page of up to 50 results, plus sponsored ones, with the total count. Each has its item id, URL, name, brand, price in yen, coupon, other offers, points, picture, rating, review count, delivery line and place, used-item line and whether it is a sponsored (PR) slot. has_next_page says when to stop. An empty list means the site found nothing. When the site answers with the page of one product, that product is the result.

- Site: biccamera.com
- Address: `reduck/biccamera.com/search-products`
- Updated: 2026-12-28 (v5)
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
- `on_sale` (boolean, optional): Only the products whose price was reduced.
- `zipCode` (string, optional): Japanese postcode the delivery lines are for, e.g. 530-0001. Omit for the site's default place (Toshima, Tokyo).
- `category` (string, optional): Top category to search in, by its id (e.g. 001100 PCs, 001120 cameras, 001150 home appliances). Omit for all products.
- `include_sold_out` (boolean, optional): Also the products that are no longer sold.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Bic Camera products" do?

Search biccamera.com (ビックカメラ.com) by keyword, with its sort order, category, reduced-price and no-longer-sold filters, page and delivery postcode: one page of up to 50 results, plus sponsored ones, with the total count. Each has its item id, URL, name, brand, price in yen, coupon, other offers, points, picture, rating, review count, delivery line and place, used-item line and whether it is a sponsored (PR) slot. has_next_page says when to stop. An empty list means the site found nothing. When the site answers with the page of one product, that product is the result.

### How do I automatically search Bic Camera products on biccamera.com?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/search-products

### Is there a biccamera.com API to search Bic Camera products?

You do not need one. "Search Bic Camera products" drives the real biccamera.com pages in a browser, so it works whether or not biccamera.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, on_sale, zipCode, category, include_sold_out.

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
