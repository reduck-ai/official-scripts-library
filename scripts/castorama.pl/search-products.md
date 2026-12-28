# Search Castorama.pl products

Automatically search Castorama.pl products on castorama.pl. Search castorama.pl (Castorama Poland) by free-text query, with the site's own sort orders, categories and filters (brand, seller, discount size, price band, rating and the attributes of the products). Returns one page of 24 results: the total count, has_next_page, the items (product id, name, link, price and struck-through list price in złoty, coupon, unit price, rating, review count, seller, badge, image) and the sorts, categories and filters the page offers, each with the value to pass back. For products sold by the pack, price is the price of the pack and unit_price the price of a square metre. coupon gives the promotion lines that the card shows under the price, null when it shows none; an offer on the whole basket that the site announces only on its home page is not in it. Partner sellers with free delivery show it in delivery; other cards show no delivery or stock line, which Get Castorama.pl product gives. An optional Polish postcode sets the delivery area, named in ships_to. A search by product code opens that product and returns it as the only item. A search with no match returns an empty list.

- Site: castorama.pl
- Address: `reduck/castorama.pl/search-products`
- Updated: 2026-12-27 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/castorama.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/castorama.pl/search-products
```

## Input

- `query` (string, required): Free-text search in Polish, or a product code, for example wiertarka.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string | null, optional): A sort value from the sorts of a previous result, for example product.price for ascending price. Leave empty for the site's relevance order.
- `filters` (array, optional): Filters to apply, each one exactly as the param of a filter value or of a category of a previous result, for example Sprzedawca=Castorama. Several combine.
- `zipCode` (string, optional): A Polish postcode to deliver to, for example 30-001, as the site's postcode box takes it. Without it the site names no place.

## Output

- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required): The currency of the prices: PLN.
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `query` (string, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `page_size` (integer | null, optional)
- `categories` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Castorama.pl products" do?

Search castorama.pl (Castorama Poland) by free-text query, with the site's own sort orders, categories and filters (brand, seller, discount size, price band, rating and the attributes of the products). Returns one page of 24 results: the total count, has_next_page, the items (product id, name, link, price and struck-through list price in złoty, coupon, unit price, rating, review count, seller, badge, image) and the sorts, categories and filters the page offers, each with the value to pass back. For products sold by the pack, price is the price of the pack and unit_price the price of a square metre. coupon gives the promotion lines that the card shows under the price, null when it shows none; an offer on the whole basket that the site announces only on its home page is not in it. Partner sellers with free delivery show it in delivery; other cards show no delivery or stock line, which Get Castorama.pl product gives. An optional Polish postcode sets the delivery area, named in ships_to. A search by product code opens that product and returns it as the only item. A search with no match returns an empty list.

### How do I automatically search Castorama.pl products on castorama.pl?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/search-products

### Is there a castorama.pl API to search Castorama.pl products?

You do not need one. "Search Castorama.pl products" drives the real castorama.pl pages in a browser, so it works whether or not castorama.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, zipCode.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, page_size, categories, has_next_page, total_results.

### Do I need to be logged in to castorama.pl?

No. It only uses pages of castorama.pl that are reachable without signing in.

### Does it change anything on castorama.pl, or only read data?

It only reads. It looks things up on castorama.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/castorama.pl/search-products
