# Search MaxiCoffee products

Automatically search MaxiCoffee products on maxicoffee.com. Search the MaxiCoffee France store by keywords and get 24 products a page, with prices in euros, stock and rating.

- Site: maxicoffee.com
- Address: `reduck/maxicoffee.com/search-products`
- Updated: 2026-12-05 (v4)
- Author: Reduck AI (reduck)

## About

Use it to compare coffee products and find one to read or add to the cart with the other MaxiCoffee scripts. Each product has its name, brand, category, barcode, link, price, old price and image. A brand or category word can open that brand's or category's page instead. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/maxicoffee.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/search-products
```

## Input

- `query` (string, required): Keywords, e.g. "moulin manuel" or "café en grain".
- `page` (integer, optional): Page of results, 24 a page, from 1.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `redirect_url` (string | null, optional)

## FAQ

### What does "Search MaxiCoffee products" do?

Search MaxiCoffee France (maxicoffee.com) by keywords, 24 products a page, in the store's order: for each product its id (pass it to Get MaxiCoffee product or Add to MaxiCoffee cart), name, brand, category, barcode, link, price and struck-through price in euros, stock, rating out of 5 and image, plus the total number of results and whether another page follows. A brand or category word can open that brand's or category's page: redirect_url then names it and the products are its own. A search with no match, or a page after the last, gives an empty list.

### How do I automatically search MaxiCoffee products on maxicoffee.com?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/search-products

### Is there a maxicoffee.com API to search MaxiCoffee products?

You do not need one. "Search MaxiCoffee products" drives the real maxicoffee.com pages in a browser, so it works whether or not maxicoffee.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns page, items, query, redirect_url, has_next_page, total_results.

### Do I need to be logged in to maxicoffee.com?

No. It only uses pages of maxicoffee.com that are reachable without signing in.

### Does it change anything on maxicoffee.com, or only read data?

It only reads. It looks things up on maxicoffee.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/maxicoffee.com/search-products
