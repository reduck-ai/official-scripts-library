# Search Joybuy products

Automatically search Joybuy products on joybuy.com. Search a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr; joybuy.com sends each visitor to the store of its country) by free-text query, with the store's own sort orders and filters: price range, category, brands, product attributes and services (in stock, JoyExpress, bestsellers, 4 stars and up), whose values List Joybuy search filters of that store gives. Returns one page of results, as many as the store puts on a page, with total_results, page_count, has_next_page, currency and items: sku_id, url, name, brand, image, price, reference price and its label, discount, member price, rating, sales count, in_stock, has_options, deal labels, badges, delivery and seller labels, and sponsored. price is the price the card shows first. It can be the price of a welcome offer, for new customers in the store's app: price_app then gives it too, and is null on the other cards. Texts are in the store's language and prices in its currency (GBP or EUR), as the store shows them. Sold-out products are included, with in_stock false. A search with no match, or a page past the last one, returns no items and has_next_page false. Product ids and filter values belong to one store.

- Site: joybuy.com
- Address: `reduck/joybuy.com/search-products`
- Updated: 2026-12-16 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: sort_default (relevance, the default), sort_dredisprice_desc (price, high to low), sort_dredisprice_asc (price, low to high), sort_sale_desc (sales, high to low), sort_winsdate_desc (new arrivals).
- `store` (string, optional): The Joybuy store: joybuy.co.uk (UK, GBP), joybuy.de (Germany, EUR) or joybuy.fr (France, EUR).
- `brands` (array, optional): Brand ids from the store's search filters. Products of any of them match.
- `category` (string, optional): One category, as the store's search filters give it, for example "cid3,5225".
- `services` (array, optional): Service and promotion filters by id, from the store's search filters, for example "redisstore" (in stock), "joyexpress", "ranking_list" (bestsellers) or "rating4up" (4 stars and up).
- `price_max` (number, optional): Maximum price, in the store's currency.
- `price_min` (number, optional): Minimum price, in the store's currency.
- `attributes` (array, optional): Product attribute values from the store's search filters, for example "2887::279".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products of the page, in page order, sold-out ones included.
- `query` (string, required)
- `store` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price in this result.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `corrected_query` (string | null, required)

## FAQ

### What does "Search Joybuy products" do?

Search a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr; joybuy.com sends each visitor to the store of its country) by free-text query, with the store's own sort orders and filters: price range, category, brands, product attributes and services (in stock, JoyExpress, bestsellers, 4 stars and up), whose values List Joybuy search filters of that store gives. Returns one page of results, as many as the store puts on a page, with total_results, page_count, has_next_page, currency and items: sku_id, url, name, brand, image, price, reference price and its label, discount, member price, rating, sales count, in_stock, has_options, deal labels, badges, delivery and seller labels, and sponsored. price is the price the card shows first. It can be the price of a welcome offer, for new customers in the store's app: price_app then gives it too, and is null on the other cards. Texts are in the store's language and prices in its currency (GBP or EUR), as the store shows them. Sold-out products are included, with in_stock false. A search with no match, or a page past the last one, returns no items and has_next_page false. Product ids and filter values belong to one store.

### How do I automatically search Joybuy products on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/search-products

### Is there a joybuy.com API to search Joybuy products?

You do not need one. "Search Joybuy products" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, store, brands, category, services, price_max, price_min, attributes.

### What does it return?

It returns url, page, items, query, store, currency, page_count, has_next_page, total_results, corrected_query.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It only reads. It looks things up on joybuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/search-products
