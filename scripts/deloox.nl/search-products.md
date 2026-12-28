# Search Deloox.nl products

Automatically search Deloox.nl products on deloox.nl. Search Deloox.nl (perfume, skincare, haircare, make-up) by free text, a product number or an EAN, with the shop's filters, price range and sort. Returns one page of results: name, brand, price in euros, picture, stock or delivery time, and each size with its own link. For a product sold in several sizes, price is the lowest one, as the result shows it (price_label "vanaf"), while url can open another size: get-product gives the price of each size. The shop sorts such a product by one of its sizes, so a list sorted by price can look out of order. A brand name opens the brand's page and a product number or EAN opens the product: the result is then what that page sells, and url says which page it is. A search with no match returns an empty list. Results show no rating, no condition and no price before a discount. Delivery is to the Netherlands, or to Belgium with country BE.

- Site: deloox.nl
- Address: `reduck/deloox.nl/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deloox.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deloox.nl/search-products
```

## Input

- `query` (string, required): What to search for: words, a brand, a product number or an EAN.
- `page` (integer, optional): Result page (12 or 24 products a page). has_next_page says when to stop.
- `sort` (string, optional): Sort order: bestsold_d (best sold), price_a (price, low to high), price_d (price, high to low), newest, rating. Default: the shop's own order.
- `limit` (integer, optional): Return at most this many products of the page. Default: all of them.
- `country` (string, optional): Delivery country: NL (the default) or BE, the two that Deloox.nl offers. Another country is refused.
- `filters` (array, optional): Filter values (brand, type, scent…), each as group:value, taken from filters of an earlier call with include_filters. Values of one group are alternatives; different groups all apply.
- `price_max` (integer, optional): Maximum price, in whole euros.
- `price_min` (integer, optional): Minimum price, in whole euros.
- `include_filters` (boolean, optional): Also return the filters the shop offers for this search, with their values.

## Output

- `url` (string, required): The page that the shop answered with: its search results, a brand or category page, or a product page.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the shop counts.
- `has_next_page` (boolean, required)
- `filters` (array, optional): Only with include_filters.
- `heading` (string | null, optional)

## FAQ

### What does "Search Deloox.nl products" do?

Search Deloox.nl (perfume, skincare, haircare, make-up) by free text, a product number or an EAN, with the shop's filters, price range and sort. Returns one page of results: name, brand, price in euros, picture, stock or delivery time, and each size with its own link. For a product sold in several sizes, price is the lowest one, as the result shows it (price_label "vanaf"), while url can open another size: get-product gives the price of each size. The shop sorts such a product by one of its sizes, so a list sorted by price can look out of order. A brand name opens the brand's page and a product number or EAN opens the product: the result is then what that page sells, and url says which page it is. A search with no match returns an empty list. Results show no rating, no condition and no price before a discount. Delivery is to the Netherlands, or to Belgium with country BE.

### How do I automatically search Deloox.nl products on deloox.nl?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/search-products

### Is there a deloox.nl API to search Deloox.nl products?

You do not need one. "Search Deloox.nl products" drives the real deloox.nl pages in a browser, so it works whether or not deloox.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, filters, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, total, filters, heading, has_next_page.

### Do I need to be logged in to deloox.nl?

No. It only uses pages of deloox.nl that are reachable without signing in.

### Does it change anything on deloox.nl, or only read data?

It only reads. It looks things up on deloox.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deloox.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deloox.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deloox.nl/search-products
