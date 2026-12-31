# Search ChastityGo products

Automatically search ChastityGo products on chastitygo.com. Search ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories) by free text, with the shop's sort orders, one page of 30 results at a time. Returns the total count, has_next_page and, for each product, its id and link (Get ChastityGo product takes either), name, SKU, price in US dollars, price before a discount, badges, picture, rating, review count and whether it is in stock. A product with several options can show a price range: price is its lowest price and price_max its highest. The results show no delivery and no stock line, so availability, delivery and shipping_price are null: Get ChastityGo product gives them. country and zipCode set the delivery place, which ships_to names; prices are the same for every place. When only one product matches, the shop opens it: it is then the only item. A search with no match returns an empty list.

- Site: chastitygo.com
- Address: `reduck/chastitygo.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chastitygo.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/search-products
```

## Input

- `query` (string, required): Free-text search query. A SKU works too.
- `page` (integer, optional): Result page, 30 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop: relevance, popularity, rating (average rating), date (latest), price (low to high), price-desc (high to low).
- `limit` (integer, optional): The most products to return from the page.
- `country` (string, optional): The country code of the delivery place, for example NL. Default: US when zipCode is given.
- `zipCode` (string, optional): The postcode of the delivery place, for example 10001: a US one, or one of country.

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string | null, required): ISO 4217 code of every price. Null when nothing matches.
- `ships_to` (string | null, required): The delivery place set, as the shop's cart holds it, for example "10001, US". Null when neither country nor zipCode is given: the results name no place.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search ChastityGo products" do?

Search ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories) by free text, with the shop's sort orders, one page of 30 results at a time. Returns the total count, has_next_page and, for each product, its id and link (Get ChastityGo product takes either), name, SKU, price in US dollars, price before a discount, badges, picture, rating, review count and whether it is in stock. A product with several options can show a price range: price is its lowest price and price_max its highest. The results show no delivery and no stock line, so availability, delivery and shipping_price are null: Get ChastityGo product gives them. country and zipCode set the delivery place, which ships_to names; prices are the same for every place. When only one product matches, the shop opens it: it is then the only item. A search with no match returns an empty list.

### How do I automatically search ChastityGo products on chastitygo.com?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/search-products

### Is there a chastitygo.com API to search ChastityGo products?

You do not need one. "Search ChastityGo products" drives the real chastitygo.com pages in a browser, so it works whether or not chastitygo.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, zipCode.

### What does it return?

It returns url, page, sort, items, query, total, currency, ships_to, has_next_page.

### Do I need to be logged in to chastitygo.com?

No. It only uses pages of chastitygo.com that are reachable without signing in.

### Does it change anything on chastitygo.com, or only read data?

It only reads. It looks things up on chastitygo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chastitygo.com/search-products
