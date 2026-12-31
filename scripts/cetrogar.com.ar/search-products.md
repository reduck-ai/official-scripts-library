# Search Cetrogar products

Automatically search Cetrogar products on cetrogar.com.ar. Search Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, by free text, 20 results a page, with the site's sort orders and filters (category, brand, price range, seller and more). Returns the total count, has_next_page and, for each product, its id, link, name, brand, price in Argentine pesos, the struck-through price and discount, the coupon (the discount for a way to pay, such as a bank transfer, that the picture announces and the price does not include), the price without national taxes, picture, seller and category. Set include_filters to get the filter values of a search, to pass back in filters. With a four-digit Argentine postcode (zipCode), the results are those of that place; without one, those of the store's default place, named in ships_to. A postcode the store does not serve is refused with cause "place_not_served". Results show no stock, delivery or rating line: those fields are null, and Get Cetrogar product gives the delivery. For words it does not know, the store lists loosely related products. A search with no match returns an empty list. The store serves 50 pages at most.

- Site: cetrogar.com.ar
- Address: `reduck/cetrogar.com.ar/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cetrogar.com.ar/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/search-products
```

## Input

- `query` (string, required): What to search for, for example "heladera" or a model name.
- `page` (integer, optional): Result page, from 1.
- `sort` (string, optional): Sort order: score_desc (Relevancia), price_asc (Menor precio), price_desc (Mayor precio), orders_desc (Más vendidos), name_asc, name_desc, release_desc (Lo más nuevo), discount_desc (Mayor descuento).
- `limit` (integer, optional): Results a page. The site shows 20. Keep the same value from one page to the next.
- `filters` (array, optional): Filters as key:value, taken from filters of an earlier call with include_filters, for example "brand:drean". Two values of one key are combined as either. A price range is "price:100000-to-500000".
- `zipCode` (string, optional): Argentine postcode, four digits ("5000"). Omit for the store's default place.
- `include_filters` (boolean, optional): Also return the filters the page offers for this search.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `filters` (array | null, required): Null without include_filters.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Cetrogar products" do?

Search Cetrogar (cetrogar.com.ar), the Argentine store of appliances, electronics, furniture and tools, by free text, 20 results a page, with the site's sort orders and filters (category, brand, price range, seller and more). Returns the total count, has_next_page and, for each product, its id, link, name, brand, price in Argentine pesos, the struck-through price and discount, the coupon (the discount for a way to pay, such as a bank transfer, that the picture announces and the price does not include), the price without national taxes, picture, seller and category. Set include_filters to get the filter values of a search, to pass back in filters. With a four-digit Argentine postcode (zipCode), the results are those of that place; without one, those of the store's default place, named in ships_to. A postcode the store does not serve is refused with cause "place_not_served". Results show no stock, delivery or rating line: those fields are null, and Get Cetrogar product gives the delivery. For words it does not know, the store lists loosely related products. A search with no match returns an empty list. The store serves 50 pages at most.

### How do I automatically search Cetrogar products on cetrogar.com.ar?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/search-products

### Is there a cetrogar.com.ar API to search Cetrogar products?

You do not need one. "Search Cetrogar products" drives the real cetrogar.com.ar pages in a browser, so it works whether or not cetrogar.com.ar offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, include_filters.

### What does it return?

It returns url, page, items, filters, has_next_page, total_results.

### Do I need to be logged in to cetrogar.com.ar?

No. It only uses pages of cetrogar.com.ar that are reachable without signing in.

### Does it change anything on cetrogar.com.ar, or only read data?

It only reads. It looks things up on cetrogar.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cetrogar.com.ar/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cetrogar.com.ar/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cetrogar.com.ar/search-products
