# Search Joybuy France products

Automatically search Joybuy France products on joybuy.fr. Search products on Joybuy France, with prices in euros, ratings, stock and deals.

- Site: joybuy.fr
- Address: `reduck/joybuy.fr/search-products`
- Updated: 2026-12-16 (v6)
- Author: Reduck AI (reduck)

## About

Use it to compare products, with the store's own sort orders and filters such as price, brand, category and in stock. Each page has 20 results with the price, discount, rating, sales count, stock and seller. Texts are in French. Sold-out products are included and marked. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 20 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: sort_default (relevance, the default), sort_dredisprice_desc (price, high to low), sort_dredisprice_asc (price, low to high), sort_sale_desc (sales, high to low), sort_winsdate_desc (new arrivals).
- `brands` (array, optional): Brand ids from List Joybuy France search filters. Products of any of them match.
- `category` (string, optional): One category, as the value List Joybuy France search filters gives, for example "cid3,5225".
- `services` (array, optional): Service and promotion filters by id, from the services of List Joybuy France search filters, for example "redisstore" (in stock), "joyexpress", "ranking_list" (bestsellers) or "rating4up" (4 stars and up).
- `price_max` (number, optional): Maximum price, in euros (EUR).
- `price_min` (number, optional): Minimum price, in euros (EUR).
- `attributes` (array, optional): Product attribute values, from the attributes and quick_filters of List Joybuy France search filters, for example "2887::279".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The products of the page, in page order, sold-out ones included.
- `query` (string, required)
- `store` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price in this result: EUR.
- `page_count` (integer | null, required): Number of result pages. Null when the page gives none.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of matching products the store counts. Null when the page gives none (a page past the last one).
- `corrected_query` (string | null, required): The query the store searched instead, when it corrected the spelling.

## FAQ

### What does "Search Joybuy France products" do?

Search Joybuy France (joybuy.fr) by free-text query, with the store's own sort orders and filters: price range, category, brands, product attributes and services (in stock, JoyExpress, bestsellers, 4 stars and up), whose values List Joybuy France search filters gives. Returns one page of 20 results with total_results, page_count, has_next_page, currency and items: sku_id, url, name, brand, image, price, reference price and its label, discount, member price, rating, sales count, in_stock, has_options, deal labels, badges, delivery and seller labels, and sponsored. price is the price the card shows first. It can be the price of a welcome offer (Offre de bienvenue), for new customers in the store's app: price_app then gives it too, and is null on the other cards. Texts are in French and prices in euros (EUR), as the store shows them. Sold-out products are included, with in_stock false. A search with no match, or a page past the last one, returns no items and has_next_page false. Product ids belong to this store: an id from joybuy.fr does not open on joybuy.co.uk or joybuy.de.

### How do I automatically search Joybuy France products on joybuy.fr?

Ask an AI agent connected to Reduck to run reduck/joybuy.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/search-products

### Is there a joybuy.fr API to search Joybuy France products?

You do not need one. "Search Joybuy France products" drives the real joybuy.fr pages in a browser, so it works whether or not joybuy.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, category, services, price_max, price_min, attributes.

### What does it return?

It returns url, page, items, query, store, currency, page_count, has_next_page, total_results, corrected_query.

### Do I need to be logged in to joybuy.fr?

No. It only uses pages of joybuy.fr that are reachable without signing in.

### Does it change anything on joybuy.fr, or only read data?

It only reads. It looks things up on joybuy.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.fr/search-products
