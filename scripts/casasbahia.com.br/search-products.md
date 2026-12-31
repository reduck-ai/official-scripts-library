# Search Casas Bahia products

Automatically search Casas Bahia products on casasbahia.com.br. Search Casas Bahia (casasbahia.com.br, Brazil) by free text, one results page at a time (20 products, plus the sponsored ones the store mixes in), with the store's sort orders, its filters and a price range. Returns the total count, the filters offered for this search with the values to pass back in filters, and for each product its item code and link (Get Casas Bahia product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card price, coupon, installments, picture, rating, review count and whether it is sponsored. coupon is the coupon the card shows, with its saving, its code and the store's rules: no price includes it, and the store often refuses it with Pix, so it then lowers the card price only. With zipCode, a Brazilian postcode (CEP), prices and stock are those of that place and ships_to names it: stock is by region, so give one when you know it. A product with no offer there has a null price and the store's out-of-stock line as availability. Cards show no delivery, so delivery and shipping_price are null here: Get Casas Bahia product gives them. A search with no match returns an empty list.

- Site: casasbahia.com.br
- Address: `reduck/casasbahia.com.br/search-products`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casasbahia.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, for example "air fryer".
- `page` (integer, optional): Results page, 20 products a page.
- `sort` (string, optional): Sort order: relevancia (most relevant, the default), popularidade (most popular), maisVendidos (best sellers), precoCrescente (lowest price), precoDecrescente (highest price).
- `filters` (array, optional): Filter values taken from filters of an earlier result, for example "marca-m349" or "desconto-20to29".
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: prices and stock are then those for that place.
- `maxPrice` (integer, optional): Maximum price in reais.
- `minPrice` (integer, optional): Minimum price in reais.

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

### What does "Search Casas Bahia products" do?

Search Casas Bahia (casasbahia.com.br, Brazil) by free text, one results page at a time (20 products, plus the sponsored ones the store mixes in), with the store's sort orders, its filters and a price range. Returns the total count, the filters offered for this search with the values to pass back in filters, and for each product its item code and link (Get Casas Bahia product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card price, coupon, installments, picture, rating, review count and whether it is sponsored. coupon is the coupon the card shows, with its saving, its code and the store's rules: no price includes it, and the store often refuses it with Pix, so it then lowers the card price only. With zipCode, a Brazilian postcode (CEP), prices and stock are those of that place and ships_to names it: stock is by region, so give one when you know it. A product with no offer there has a null price and the store's out-of-stock line as availability. Cards show no delivery, so delivery and shipping_price are null here: Get Casas Bahia product gives them. A search with no match returns an empty list.

### How do I automatically search Casas Bahia products on casasbahia.com.br?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/search-products

### Is there a casasbahia.com.br API to search Casas Bahia products?

You do not need one. "Search Casas Bahia products" drives the real casasbahia.com.br pages in a browser, so it works whether or not casasbahia.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to casasbahia.com.br?

No. It only uses pages of casasbahia.com.br that are reachable without signing in.

### Does it change anything on casasbahia.com.br, or only read data?

It only reads. It looks things up on casasbahia.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casasbahia.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casasbahia.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casasbahia.com.br/search-products
