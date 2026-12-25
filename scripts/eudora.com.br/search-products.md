# Search Eudora products

Automatically search Eudora products on eudora.com.br. Search eudora.com.br (Eudora's store in Brazil: perfume, make-up, hair and skin care) by free text, with the site's sort orders, price range, filters and pages of 36 results. Give zipCode, a Brazilian postal code (CEP), to see the store as a shopper there. Returns query, page, url, currency (BRL), total_results, has_next_page, the filters the page offers, and items: each product's sku, url, name, brand, price, list price (struck-through), discount label, badges (for example "LEVE 2, PAGUE 1"), installments line, picture, rating and review count, availability ("Indisponível" when out of stock), the card's free-delivery line and the postal code it is for (ships_to). A search with no match returns an empty list. The site answers some searches with a category or brand page, whose products are returned, and a product code with the product's page, returned as the only item. A postal code that does not exist, or a filter the page does not offer, ends the run with an error that says so.

- Site: eudora.com.br
- Address: `reduck/eudora.com.br/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eudora.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "diva esplendida", or a product code, e.g. "E93541".
- `page` (integer, optional): Result page, 36 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: lowest price, highest price, biggest discounts, best rated, best sellers, newest. Omit for relevance, the site's default.
- `filters` (array, optional): Filters to apply, by their id from filters in the output of the same search, e.g. ["categoria:feminina", "ocasiao:noite"]. Several of one group widen it; several groups narrow the results.
- `zipCode` (string, optional): Brazilian postal code (CEP) to deliver to, e.g. "01310-100". Omit for no place, the site's default.
- `max_price` (integer, optional): Highest price, in whole reais.
- `min_price` (integer, optional): Lowest price, in whole reais.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): BRL, the currency of every price of the page.
- `has_next_page` (boolean, required)
- `filters` (array, optional): The filters the page offers for this search, without those already applied. Empty when the search opens a product.
- `total_results` (integer | null, optional): The count of products the page says it found. Null when it shows none.

## FAQ

### What does "Search Eudora products" do?

Search eudora.com.br (Eudora's store in Brazil: perfume, make-up, hair and skin care) by free text, with the site's sort orders, price range, filters and pages of 36 results. Give zipCode, a Brazilian postal code (CEP), to see the store as a shopper there. Returns query, page, url, currency (BRL), total_results, has_next_page, the filters the page offers, and items: each product's sku, url, name, brand, price, list price (struck-through), discount label, badges (for example "LEVE 2, PAGUE 1"), installments line, picture, rating and review count, availability ("Indisponível" when out of stock), the card's free-delivery line and the postal code it is for (ships_to). A search with no match returns an empty list. The site answers some searches with a category or brand page, whose products are returned, and a product code with the product's page, returned as the only item. A postal code that does not exist, or a filter the page does not offer, ends the run with an error that says so.

### How do I automatically search Eudora products on eudora.com.br?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/search-products

### Is there a eudora.com.br API to search Eudora products?

You do not need one. "Search Eudora products" drives the real eudora.com.br pages in a browser, so it works whether or not eudora.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to eudora.com.br?

No. It only uses pages of eudora.com.br that are reachable without signing in.

### Does it change anything on eudora.com.br, or only read data?

It only reads. It looks things up on eudora.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eudora.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eudora.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eudora.com.br/search-products
