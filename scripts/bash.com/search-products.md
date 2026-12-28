# Search Bash products

Automatically search Bash products on bash.com. Search bash.com (South Africa) by free text, with the site's sort and its filters (department, category, brand, size, colour, store and the others its filter column shows). Returns one page of up to 43 results: query, page, pages, total, currency (ZAR), the filters the page offers with their values, and items with name, brand, URL, price, coupon (the card's promotion to pay less, such as BUY 2 GET 20% OFF), price before the discount, discount percentage, the card's badges and picture. A search card shows no rating, stock or delivery line: those fields are null, Get Bash product gives them. An empty list means the site found nothing.

- Site: bash.com
- Address: `reduck/bash.com/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bash.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bash.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 43 results a page. pages in the output says how many there are.
- `sort` (string, optional): Sort order: OrderByPriceASC (lowest price) or OrderByPriceDESC (highest price). Omit for the site's default order.
- `filters` (array, optional): Filters as group:value, taken from filters of an earlier search (for example Brand:Nike, Colour:White). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `pages` (integer | null, optional)
- `total` (integer | null, optional)

## FAQ

### What does "Search Bash products" do?

Search bash.com (South Africa) by free text, with the site's sort and its filters (department, category, brand, size, colour, store and the others its filter column shows). Returns one page of up to 43 results: query, page, pages, total, currency (ZAR), the filters the page offers with their values, and items with name, brand, URL, price, coupon (the card's promotion to pay less, such as BUY 2 GET 20% OFF), price before the discount, discount percentage, the card's badges and picture. A search card shows no rating, stock or delivery line: those fields are null, Get Bash product gives them. An empty list means the site found nothing.

### How do I automatically search Bash products on bash.com?

Ask an AI agent connected to Reduck to run reduck/bash.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/search-products

### Is there a bash.com API to search Bash products?

You do not need one. "Search Bash products" drives the real bash.com pages in a browser, so it works whether or not bash.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters.

### What does it return?

It returns url, page, items, pages, query, total, filters, currency.

### Do I need to be logged in to bash.com?

No. It only uses pages of bash.com that are reachable without signing in.

### Does it change anything on bash.com, or only read data?

It only reads. It looks things up on bash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bash.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bash.com/search-products
