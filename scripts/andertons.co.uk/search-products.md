# Search Andertons products

Automatically search Andertons products on andertons.co.uk. Search Andertons Music Co. (andertons.co.uk), the UK musical instrument shop, by free text, with the shop's own sort, price range, stock and offers filters, and any other filter of its left column (brand, colour, department, pickup configuration…), whose ids and values the result lists in filters. Returns one page of up to 48 products: name, brand, price and price before a discount in pounds, stock line, rating, review count, picture, link, promotion text, and the condition of second hand and B-stock products. When nothing matches exactly, Andertons can still list loosely related products; items is empty only when the shop says it found nothing. Result cards show no delivery line: Get Andertons product gives it.

- Site: andertons.co.uk
- Address: `reduck/andertons.co.uk/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/andertons.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant), name_asc, name_desc, price_asc, price_desc, newest (Recently Added), saving_percent and saving_value (Biggest Saving, in % and in £).
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): Filters of the left column, each as id:value taken from filters of an earlier search, e.g. brand:Fender or colour:Black. Values of one filter are alternatives; different filters all apply.
- `in_stock` (boolean, optional): Only the products in stock (Show In Stock).
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `offers_only` (boolean, optional): Only the products on offer (Show All Offers).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Andertons products" do?

Search Andertons Music Co. (andertons.co.uk), the UK musical instrument shop, by free text, with the shop's own sort, price range, stock and offers filters, and any other filter of its left column (brand, colour, department, pickup configuration…), whose ids and values the result lists in filters. Returns one page of up to 48 products: name, brand, price and price before a discount in pounds, stock line, rating, review count, picture, link, promotion text, and the condition of second hand and B-stock products. When nothing matches exactly, Andertons can still list loosely related products; items is empty only when the shop says it found nothing. Result cards show no delivery line: Get Andertons product gives it.

### How do I automatically search Andertons products on andertons.co.uk?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/search-products

### Is there a andertons.co.uk API to search Andertons products?

You do not need one. "Search Andertons products" drives the real andertons.co.uk pages in a browser, so it works whether or not andertons.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, in_stock, price_max, price_min, offers_only.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to andertons.co.uk?

No. It only uses pages of andertons.co.uk that are reachable without signing in.

### Does it change anything on andertons.co.uk, or only read data?

It only reads. It looks things up on andertons.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/andertons.co.uk/search-products
