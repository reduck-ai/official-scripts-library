# Search O Boticário products

Automatically search O Boticário products on boticario.com.br. Search boticario.com.br (O Boticário's store in Brazil) by free text, with the site's sort orders and its pages of 36 results. Give zipCode, a Brazilian postal code (CEP), to see what can be had there: stores near it ship products that are out of stock online. Returns query, page, url, currency (BRL), total_results, has_next_page and items: each product's sku, url, name, brand, price, coupon (what to do to pay less: a coupon, buying several, the loyalty programme), member offer, list price (struck-through), discount label, badges (for example "MENOR PREÇO DO MÊS"), installments line, picture, rating and review count, availability ("Indisponível" when out of stock), the card's free-delivery line and the postal code it is for (ships_to). A search with no match returns an empty list (the site then shows recommendations, which are left out). A postal code that does not exist ends the run with an error that says so. When the site answers a search with a category page, its products are returned.

- Site: boticario.com.br
- Address: `reduck/boticario.com.br/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boticario.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "perfume".
- `page` (integer, optional): Result page, 36 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: lowest price, highest price, biggest discounts, best rated, best sellers, newest. Omit for relevance, the site's default.
- `zipCode` (string, optional): Brazilian postal code (CEP) to deliver to, e.g. "01310-100". It decides which products are available, as stores near it ship too. Omit for no place, the site's default.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): BRL, the currency of every price of the page.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional): The count of products the page says it found. Null when it shows none.

## FAQ

### What does "Search O Boticário products" do?

Search boticario.com.br (O Boticário's store in Brazil) by free text, with the site's sort orders and its pages of 36 results. Give zipCode, a Brazilian postal code (CEP), to see what can be had there: stores near it ship products that are out of stock online. Returns query, page, url, currency (BRL), total_results, has_next_page and items: each product's sku, url, name, brand, price, coupon (what to do to pay less: a coupon, buying several, the loyalty programme), member offer, list price (struck-through), discount label, badges (for example "MENOR PREÇO DO MÊS"), installments line, picture, rating and review count, availability ("Indisponível" when out of stock), the card's free-delivery line and the postal code it is for (ships_to). A search with no match returns an empty list (the site then shows recommendations, which are left out). A postal code that does not exist ends the run with an error that says so. When the site answers a search with a category page, its products are returned.

### How do I automatically search O Boticário products on boticario.com.br?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/search-products

### Is there a boticario.com.br API to search O Boticário products?

You do not need one. "Search O Boticário products" drives the real boticario.com.br pages in a browser, so it works whether or not boticario.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, zipCode.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to boticario.com.br?

No. It only uses pages of boticario.com.br that are reachable without signing in.

### Does it change anything on boticario.com.br, or only read data?

It only reads. It looks things up on boticario.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boticario.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boticario.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boticario.com.br/search-products
