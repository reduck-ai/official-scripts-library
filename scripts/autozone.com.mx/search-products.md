# Search AutoZone Mexico products

Automatically search AutoZone Mexico products on autozone.com.mx. Search autozone.com.mx by keywords, part number or SKU and return one page of 24 products with price in Mexican pesos, price before a discount, refundable core deposit, rating, picture, brand, part number and the pickup line of the store the prices are for. Optional: a sort order, a price range, one filter taken from filters, and a postcode of Mexico that sets the nearest store (default: a store in central Mexico City). The site answers some searches with a category, a brand or a single product page: the products of that page are returned and redirect_url gives its address. The site sells for pickup in store, so shipping_price and delivery are null. Some parts have no price at a store: their price is null and availability says so. A search with no match returns an empty list.

- Site: autozone.com.mx
- Address: `reduck/autozone.com.mx/search-products`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com.mx/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/search-products
```

## Input

- `query` (string, required): Search text, best in Spanish: keywords ("aceite sintetico"), a part number ("47-DLG") or a SKU ("392033").
- `page` (integer, optional): Result page, 24 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: featured, price from low to high, price from high to low, recently added, best sellers.
- `filter` (string, optional): One filter of the page, by the id of a value in filters of an earlier call for the same query.
- `zipCode` (string, optional): A postcode of Mexico (64000): the store the site's finder lists first for it sets prices and stock. Default: a store in central Mexico City.
- `price_max` (number, optional): Maximum price, in Mexican pesos.
- `price_min` (number, optional): Minimum price, in Mexican pesos.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of the page, with the first 10 values of each.
- `ships_to` (string | null, required): The store the page names: prices and stock are for it.
- `redirect_url` (string | null, required): The category, brand or product page the site opened instead of a result list. Null when it listed results.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `corrected_query` (string | null, required): The text the site searched instead, when it corrected the query.

## FAQ

### What does "Search AutoZone Mexico products" do?

Search autozone.com.mx by keywords, part number or SKU and return one page of 24 products with price in Mexican pesos, price before a discount, refundable core deposit, rating, picture, brand, part number and the pickup line of the store the prices are for. Optional: a sort order, a price range, one filter taken from filters, and a postcode of Mexico that sets the nearest store (default: a store in central Mexico City). The site answers some searches with a category, a brand or a single product page: the products of that page are returned and redirect_url gives its address. The site sells for pickup in store, so shipping_price and delivery are null. Some parts have no price at a store: their price is null and availability says so. A search with no match returns an empty list.

### How do I automatically search AutoZone Mexico products on autozone.com.mx?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/search-products

### Is there a autozone.com.mx API to search AutoZone Mexico products?

You do not need one. "Search AutoZone Mexico products" drives the real autozone.com.mx pages in a browser, so it works whether or not autozone.com.mx offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filter, zipCode, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, ships_to, redirect_url, has_next_page, total_results, corrected_query.

### Do I need to be logged in to autozone.com.mx?

No. It only uses pages of autozone.com.mx that are reachable without signing in.

### Does it change anything on autozone.com.mx, or only read data?

It only reads. It looks things up on autozone.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com.mx/search-products
