# Search Desigual products

Automatically search Desigual products on desigual.com. Search the online store of Desigual (desigual.com) by free text or product code. Returns one page of products, each with its id and link (Get Desigual product takes both), name, price, price before the discount, lowest price of the last 30 days when the store gives it, pictures and colour, plus the number of products found and has_next_page. coupon is the lower price that members get, when the card shows one, as during the private sales. sort takes the orders the store offers, price_min and price_max keep a price range, and filters narrows the search by size, colour, collection, product type or occasion, with the values that filters gives in the output; a filter the store does not offer is refused. country searches the store of another country in Desigual's country picker, with its prices, currency and language; without it, the store of Spain. A product exists once per colour. Cards show no stock, delivery or rating, so availability, delivery, shipping_price, rating and review_count are null: Get Desigual product gives the stock and delivery lines. For some words, such as rebajas, the store opens a category page: its products are then returned, and url says which page. A search with no match returns an empty list.

- Site: desigual.com
- Address: `reduck/desigual.com/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/desigual.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/desigual.com/search-products
```

## Input

- `query` (string, required): Free text or a product code, in the language of the store searched (Spanish for Spain).
- `page` (integer, optional): Page of results.
- `sort` (string, optional): Order of the results: recommended (the store's own), price_asc, price_desc or newest. The store sorts a reduced product by its price before the discount.
- `limit` (integer, optional): Products per page. The store shows 20.
- `country` (string, optional): Country code (FR) of the store to search, from Desigual's country picker. Default: Spain (ES). IC is the Canary Islands.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call for the same query, for example size:M or refinementColor:Azul. Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Maximum price, in the currency of the store. The store compares it with the price before the discount, so a reduced product whose earlier price is higher is left out.
- `price_min` (number, optional): Minimum price, in the currency of the store. The store compares it with the price before the discount.

## Output

- `url` (string, required): The page the store answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the store offers for this search. The one with the id price gives ranges for price_min and price_max.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Desigual products" do?

Search the online store of Desigual (desigual.com) by free text or product code. Returns one page of products, each with its id and link (Get Desigual product takes both), name, price, price before the discount, lowest price of the last 30 days when the store gives it, pictures and colour, plus the number of products found and has_next_page. coupon is the lower price that members get, when the card shows one, as during the private sales. sort takes the orders the store offers, price_min and price_max keep a price range, and filters narrows the search by size, colour, collection, product type or occasion, with the values that filters gives in the output; a filter the store does not offer is refused. country searches the store of another country in Desigual's country picker, with its prices, currency and language; without it, the store of Spain. A product exists once per colour. Cards show no stock, delivery or rating, so availability, delivery, shipping_price, rating and review_count are null: Get Desigual product gives the stock and delivery lines. For some words, such as rebajas, the store opens a category page: its products are then returned, and url says which page. A search with no match returns an empty list.

### How do I automatically search Desigual products on desigual.com?

Ask an AI agent connected to Reduck to run reduck/desigual.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/search-products

### Is there a desigual.com API to search Desigual products?

You do not need one. "Search Desigual products" drives the real desigual.com pages in a browser, so it works whether or not desigual.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, has_next_page, total_results.

### Do I need to be logged in to desigual.com?

No. It only uses pages of desigual.com that are reachable without signing in.

### Does it change anything on desigual.com, or only read data?

It only reads. It looks things up on desigual.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/desigual.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/desigual.com/search-products
