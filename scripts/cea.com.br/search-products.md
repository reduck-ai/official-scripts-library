# Search C&A Brazil products

Automatically search C&A Brazil products on cea.com.br. Search cea.com.br (C&A Brazil) by free text, with the site's sort orders, its filters (color, type, size, brand, gender, category...) and a price range. Returns one page of up to 48 products in the site's order, the total count, whether a next page exists, and the filters this search offers with their values. Each product has its id and link (both taken by Get C&A Brazil product), name, brand, price in reais, the struck-through price when reduced, the coupon or multi-buy offer that lowers its price (for example "cupom MAISPROMO: 30% off em 3 peças ou mais"), pictures, labels, and its colors when it has several. With zipCode, a Brazilian postcode (CEP), each product also has its delivery line, delivery price and pickup line for that place, as its own page gives them; without it the site names no place and these fields are null. Cards show no rating: Get C&A Brazil product has it. Only products in stock are listed, as on the site. A search with no match returns an empty list.

- Site: cea.com.br
- Address: `reduck/cea.com.br/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cea.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cea.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, in Portuguese, for example "vestido longo".
- `page` (integer, optional): Result page, of limit products a page.
- `sort` (string, optional): Sort order: relevant (the default), newest, discountDESC (biggest discount), priceDESC, priceASC.
- `limit` (integer, optional): Products a page, 48 as on the site by default. Keep the same limit from one page to the next.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "Cor:Preto" or "AvailableSizes.name:M". Two values of one key widen the search, two keys narrow it.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, for the delivery and pickup lines of each product.
- `max_price` (number, optional): Highest price, in reais.
- `min_price` (number, optional): Lowest price, in reais.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search C&A Brazil products" do?

Search cea.com.br (C&A Brazil) by free text, with the site's sort orders, its filters (color, type, size, brand, gender, category...) and a price range. Returns one page of up to 48 products in the site's order, the total count, whether a next page exists, and the filters this search offers with their values. Each product has its id and link (both taken by Get C&A Brazil product), name, brand, price in reais, the struck-through price when reduced, the coupon or multi-buy offer that lowers its price (for example "cupom MAISPROMO: 30% off em 3 peças ou mais"), pictures, labels, and its colors when it has several. With zipCode, a Brazilian postcode (CEP), each product also has its delivery line, delivery price and pickup line for that place, as its own page gives them; without it the site names no place and these fields are null. Cards show no rating: Get C&A Brazil product has it. Only products in stock are listed, as on the site. A search with no match returns an empty list.

### How do I automatically search C&A Brazil products on cea.com.br?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/search-products

### Is there a cea.com.br API to search C&A Brazil products?

You do not need one. "Search C&A Brazil products" drives the real cea.com.br pages in a browser, so it works whether or not cea.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to cea.com.br?

No. It only uses pages of cea.com.br that are reachable without signing in.

### Does it change anything on cea.com.br, or only read data?

It only reads. It looks things up on cea.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cea.com.br/search-products
