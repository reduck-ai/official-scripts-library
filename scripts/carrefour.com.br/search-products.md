# Search Carrefour Brazil products

Automatically search Carrefour Brazil products on carrefour.com.br. Search Carrefour Brazil (carrefour.com.br, the Shopping store: electronics, appliances, home, tyres and more) by free text, one page of 15 results at a time, with the site's sort orders, its filters (department, category, brand, seller, product attributes) and a price range. Returns the total count, whether a next page exists, the filters this search offers with the values to pass back in filters, and for each product its SKU id and link (Get Carrefour Brazil product takes either), name, brand, price in reais (the Pix price the card shows first), the struck-through price when the card shows one, the Pix discount, the card price, installments, picture, badges, the store's coupon when the card draws its stamp (its code to type and what it saves, such as "Cupom TV100: R$100 OFF nas suas compras"), seller and availability ("Produto Indisponível" with a null price when nobody sells it). With zipCode, a Brazilian postcode (CEP), the results are those of that place and ships_to names it. Cards show no rating and no delivery line: Get Carrefour Brazil product gives the delivery for a postcode. The site goes up to 50 pages. When it answers a search with another of its pages, the products of that page are returned and redirect gives its path. A search with no match returns an empty list. Groceries are sold on another site of Carrefour, which this script does not search.

- Site: carrefour.com.br
- Address: `reduck/carrefour.com.br/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 15 products a page. The site goes up to 50.
- `sort` (string, optional): Sort order: relevance (the default), orders_desc (best sellers), release_desc (newest), discount_desc (biggest discount), price_desc, price_asc, name_asc, name_desc.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "brand:mondial" or "category-1:eletroportateis". Several values of one key are alternatives.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: the results, their price and stock are then those for that place. Without it the page names no place.
- `price_max` (number, optional): Maximum price in reais, before the Pix discount.
- `price_min` (number, optional): Minimum price in reais, before the Pix discount.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `redirect` (string | null, required): The path of the page the site answered the search with, null when it answered with search results.
- `ships_to` (string | null, required): The place the results are for. Null without zipCode.
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Carrefour Brazil products" do?

Search Carrefour Brazil (carrefour.com.br, the Shopping store: electronics, appliances, home, tyres and more) by free text, one page of 15 results at a time, with the site's sort orders, its filters (department, category, brand, seller, product attributes) and a price range. Returns the total count, whether a next page exists, the filters this search offers with the values to pass back in filters, and for each product its SKU id and link (Get Carrefour Brazil product takes either), name, brand, price in reais (the Pix price the card shows first), the struck-through price when the card shows one, the Pix discount, the card price, installments, picture, badges, the store's coupon when the card draws its stamp (its code to type and what it saves, such as "Cupom TV100: R$100 OFF nas suas compras"), seller and availability ("Produto Indisponível" with a null price when nobody sells it). With zipCode, a Brazilian postcode (CEP), the results are those of that place and ships_to names it. Cards show no rating and no delivery line: Get Carrefour Brazil product gives the delivery for a postcode. The site goes up to 50 pages. When it answers a search with another of its pages, the products of that page are returned and redirect gives its path. A search with no match returns an empty list. Groceries are sold on another site of Carrefour, which this script does not search.

### How do I automatically search Carrefour Brazil products on carrefour.com.br?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/search-products

### Is there a carrefour.com.br API to search Carrefour Brazil products?

You do not need one. "Search Carrefour Brazil products" drives the real carrefour.com.br pages in a browser, so it works whether or not carrefour.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, redirect, ships_to, total_count, has_next_page.

### Do I need to be logged in to carrefour.com.br?

No. It only uses pages of carrefour.com.br that are reachable without signing in.

### Does it change anything on carrefour.com.br, or only read data?

It only reads. It looks things up on carrefour.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.com.br/search-products
