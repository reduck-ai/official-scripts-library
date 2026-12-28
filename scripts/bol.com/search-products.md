# Search bol.com products

Automatically search bol.com products on bol.com. Search bol.com and get one page of products, with price in euros, seller, rating and reviews.

- Site: bol.com
- Address: `reduck/bol.com/search-products`
- Updated: 2026-12-27 (v11)
- Author: Reduck AI (reduck)

## About

Use it to compare products on the Dutch bol.com store. Each product shows its brand, seller, whether it is sponsored and whether you can buy it now. You also get the categories that narrow the search and the number of the last page. Pass a product id to Get bol.com product for details. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bol.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bol.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the bol.com search box (Dutch terms give the best results).
- `page` (integer, optional): Result page, starting at 1. The last page number is returned as max_page.
- `country` (string, optional): The country of the store, as bol.com's country picker offers it: NL (Netherlands) or BE (Belgium), the only two. Results, prices and delivery are those of that country.
- `category_id` (string, optional): Category id taken from the categories of an earlier search, to keep only that category.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of every price of the search: bol.com sells in euros (EUR).
- `max_page` (integer | null, required)
- `categories` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search bol.com products" do?

Search bol.com (Netherlands, Dutch site) by free text and get one page of results: for each product its id, name, link, brand, seller, price in euros, coupon (how to pay less than the price: a Select membership, a quantity, 2 + 1 gratis, cashback), picture, rating, review count, availability, condition, delivery line, whether it is sponsored and whether it has an offer to buy now. Also returns the number of the last page and the product categories the search offers, each with the id to pass back as category_id to narrow the search. Page 1 is the default; stop paging at the last page; a page past the last returns an empty list. Pass a product id to Get bol.com product.

### How do I automatically search bol.com products on bol.com?

Ask an AI agent connected to Reduck to run reduck/bol.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/search-products

### Is there a bol.com API to search bol.com products?

You do not need one. "Search bol.com products" drives the real bol.com pages in a browser, so it works whether or not bol.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, category_id.

### What does it return?

It returns page, items, query, currency, max_page, categories, has_next_page.

### Do I need to be logged in to bol.com?

No. It only uses pages of bol.com that are reachable without signing in.

### Does it change anything on bol.com, or only read data?

It only reads. It looks things up on bol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bol.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bol.com/search-products
