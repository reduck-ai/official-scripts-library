# Search Época Cosméticos products

Automatically search Época Cosméticos products on epocacosmeticos.com.br. Search epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store: perfume, make-up, hair and skin care) by free text, with the site's sort orders, its filters and a price range. Returns one page of up to 24 products in the site's order, the total count, whether a next page exists, and the filters this search offers with their values. Each product has its id and link (Get Época Cosméticos product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card installments, labels, seller, picture, rating, review count and sizes or shades with their own prices. The price is that of the cheapest size or shade in stock, as on the card. A product out of stock has a null price and "Produto indisponível" as availability. With zipCode, a Brazilian postcode (CEP), each product also has its delivery line and delivery price for that place, as its own page gives them; without it the site names no place and these fields are null. Sponsored products are left out. A search with no match returns an empty list.

- Site: epocacosmeticos.com.br
- Address: `reduck/epocacosmeticos.com.br/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epocacosmeticos.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, in Portuguese, for example "protetor solar facial".
- `page` (integer, optional): Result page, 24 products a page.
- `sort` (string, optional): Sort order: relevance (the default), price_desc, price_asc (in stock only, as on the site), name_asc, name_desc, newest.
- `limit` (integer, optional): Keep only the first products of the page.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "product_brand:MAC". Two values of one key widen the search, two keys narrow it.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100, for the delivery line of each product.
- `max_price` (number, optional): Highest price, in reais, on the card price (before the Pix discount).
- `min_price` (number, optional): Lowest price, in reais, on the card price (before the Pix discount).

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

### What does "Search Época Cosméticos products" do?

Search epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store: perfume, make-up, hair and skin care) by free text, with the site's sort orders, its filters and a price range. Returns one page of up to 24 products in the site's order, the total count, whether a next page exists, and the filters this search offers with their values. Each product has its id and link (Get Época Cosméticos product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, card installments, labels, seller, picture, rating, review count and sizes or shades with their own prices. The price is that of the cheapest size or shade in stock, as on the card. A product out of stock has a null price and "Produto indisponível" as availability. With zipCode, a Brazilian postcode (CEP), each product also has its delivery line and delivery price for that place, as its own page gives them; without it the site names no place and these fields are null. Sponsored products are left out. A search with no match returns an empty list.

### How do I automatically search Época Cosméticos products on epocacosmeticos.com.br?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/search-products

### Is there a epocacosmeticos.com.br API to search Época Cosméticos products?

You do not need one. "Search Época Cosméticos products" drives the real epocacosmeticos.com.br pages in a browser, so it works whether or not epocacosmeticos.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to epocacosmeticos.com.br?

No. It only uses pages of epocacosmeticos.com.br that are reachable without signing in.

### Does it change anything on epocacosmeticos.com.br, or only read data?

It only reads. It looks things up on epocacosmeticos.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epocacosmeticos.com.br/search-products
