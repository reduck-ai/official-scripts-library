# Search Media Expert products

Automatically search Media Expert products on mediaexpert.pl. Search mediaexpert.pl, the Polish electronics shop, by free text. Returns one page of 30 results in the site's order: each product's URL, id, code, name, price in złoty (the price with a promo code when the card shows one, with the price before the code, the code and its end date), list price, lowest price of the last 30 days, pictures, availability, delivery estimate, rating and review count. Also returns the total number of results, the number of pages and whether there is a next page. A search that matches nothing returns an empty list.

- Site: mediaexpert.pl
- Address: `reduck/mediaexpert.pl/search-products`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediaexpert.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/search-products
```

## Input

- `query` (string, required): What to search for, as typed in the site's search box.
- `page` (integer, optional): The page of results, 30 per page.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Media Expert products" do?

Search mediaexpert.pl, the Polish electronics shop, by free text. Returns one page of 30 results in the site's order: each product's URL, id, code, name, price in złoty (the price with a promo code when the card shows one, with the price before the code, the code and its end date), list price, lowest price of the last 30 days, pictures, availability, delivery estimate, rating and review count. Also returns the total number of results, the number of pages and whether there is a next page. A search that matches nothing returns an empty list.

### How do I automatically search Media Expert products on mediaexpert.pl?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/search-products

### Is there a mediaexpert.pl API to search Media Expert products?

You do not need one. "Search Media Expert products" drives the real mediaexpert.pl pages in a browser, so it works whether or not mediaexpert.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to mediaexpert.pl?

No. It only uses pages of mediaexpert.pl that are reachable without signing in.

### Does it change anything on mediaexpert.pl, or only read data?

It only reads. It looks things up on mediaexpert.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediaexpert.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediaexpert.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediaexpert.pl/search-products
