# Search Dafiti products

Automatically search Dafiti products on dafiti.com.br. Search dafiti.com.br (Dafiti Brazil: shoes, clothes, accessories, beauty and home) by free text, with the site's sort orders, its filters (size, gender, category, brand, color, material, seller, free shipping...) and a price range. Returns one page of up to 36 products in the site's order, sponsored ones included and marked, the total count, whether a next page exists, and the filters this search offers with the values to pass back in filters. Each product has its sku and link (Get Dafiti product takes either), name, brand, price in reais as the card shows it first (price_note says "no Pix" when it is the price for that payment), the struck-through price and the discount when reduced, installments, pictures, seller, category, labels ("FRETE GRÁTIS", "NOVIDADE"), average rating and review count. coupon is the store-wide offer that the page shows (a discount on a first purchase for signing up by email), the same for every product: it covers selected products only, and the page does not say which. The site shows no delivery place and quotes delivery only at the checkout of a signed-in shopper, so ships_to is null, and delivery is the card's free delivery label or null. A search whose filters match nothing, or a page after the last one, returns an empty list. For words it does not know, Dafiti shows products of its own choice instead of an empty list, so check the names. A product's sku as the query gives that product alone.

- Site: dafiti.com.br
- Address: `reduck/dafiti.com.br/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dafiti.com.br/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/search-products
```

## Input

- `query` (string, required): Free-text search, in Portuguese, for example "vestido longo".
- `page` (integer, optional): Result page, up to 36 products a page.
- `sort` (string, optional): Sort order: popular (the default), novelty (newest), price_asc, price_desc, discount_desc (biggest discount).
- `limit` (integer, optional): Keep only the first products of the page.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "size:38", "brand:Nike" or "categories_ids:5". Two values of one key widen the search, two keys narrow it.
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

### What does "Search Dafiti products" do?

Search dafiti.com.br (Dafiti Brazil: shoes, clothes, accessories, beauty and home) by free text, with the site's sort orders, its filters (size, gender, category, brand, color, material, seller, free shipping...) and a price range. Returns one page of up to 36 products in the site's order, sponsored ones included and marked, the total count, whether a next page exists, and the filters this search offers with the values to pass back in filters. Each product has its sku and link (Get Dafiti product takes either), name, brand, price in reais as the card shows it first (price_note says "no Pix" when it is the price for that payment), the struck-through price and the discount when reduced, installments, pictures, seller, category, labels ("FRETE GRÁTIS", "NOVIDADE"), average rating and review count. coupon is the store-wide offer that the page shows (a discount on a first purchase for signing up by email), the same for every product: it covers selected products only, and the page does not say which. The site shows no delivery place and quotes delivery only at the checkout of a signed-in shopper, so ships_to is null, and delivery is the card's free delivery label or null. A search whose filters match nothing, or a page after the last one, returns an empty list. For words it does not know, Dafiti shows products of its own choice instead of an empty list, so check the names. A product's sku as the query gives that product alone.

### How do I automatically search Dafiti products on dafiti.com.br?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/search-products

### Is there a dafiti.com.br API to search Dafiti products?

You do not need one. "Search Dafiti products" drives the real dafiti.com.br pages in a browser, so it works whether or not dafiti.com.br offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, max_price, min_price.

### What does it return?

It returns url, page, items, query, filters, currency, total_count, has_next_page.

### Do I need to be logged in to dafiti.com.br?

No. It only uses pages of dafiti.com.br that are reachable without signing in.

### Does it change anything on dafiti.com.br, or only read data?

It only reads. It looks things up on dafiti.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dafiti.com.br/search-products
