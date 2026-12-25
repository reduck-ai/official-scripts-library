# Search Eneba products

Automatically search Eneba products on eneba.com. Search Eneba, a marketplace of digital goods (game keys, gift cards, top-ups, subscriptions, software), by free text, 20 results a page, with the store's own sort and filters: price range, product type, platform, activation region, genre and operating system. Each result has its name, URL, lowest price among its sellers and currency, the price before the discount and the discount label when the card shows them, picture, activation region, platform, type and cashback. availability is "Sold out" for a product nobody sells now, and its price is then null; it is null for a product on sale, as the card shows no stock line. Everything is delivered online: cards show no delivery line, rating or condition. filters lists the values each filter takes for this search. country picks the store's region, which changes the results; currency is separate, and both default to what the store gives the browser. ships_to is the store region the page is set to. A search without a match gives an empty list.

- Site: eneba.com
- Address: `reduck/eneba.com/search-products`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eneba.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eneba.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example "minecraft".
- `os` (array, optional): Operating systems, from filters: windows, mac, linux.
- `page` (integer, optional): Result page, 20 products each. The store stops at page 50.
- `sort` (string, optional): Sort order: most popular (the default), price, release date or name.
- `limit` (integer, optional): How many products of the page to return, from its top.
- `types` (array, optional): Product types, from filters, for example game, dlc, giftcard.
- `genres` (array, optional): Genres, from filters, for example racing-games.
- `country` (string, optional): Country code (MX) of the store region to browse, from the 54 countries of the store's settings. Any other is refused.
- `regions` (array, optional): Regions the product is activated in, from filters, for example global, europe, mexico.
- `currency` (string, optional): Currency code (MXN) to show prices in, from the store's settings.
- `platforms` (array, optional): Platforms the product is redeemed on, from filters, for example steam, xbox, psn.
- `price_max` (number, optional): Highest price, in the currency of the page.
- `price_min` (number, optional): Lowest price, in the currency of the page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of matches. The page writes 1000+ above 1000.

## FAQ

### What does "Search Eneba products" do?

Search Eneba, a marketplace of digital goods (game keys, gift cards, top-ups, subscriptions, software), by free text, 20 results a page, with the store's own sort and filters: price range, product type, platform, activation region, genre and operating system. Each result has its name, URL, lowest price among its sellers and currency, the price before the discount and the discount label when the card shows them, picture, activation region, platform, type and cashback. availability is "Sold out" for a product nobody sells now, and its price is then null; it is null for a product on sale, as the card shows no stock line. Everything is delivered online: cards show no delivery line, rating or condition. filters lists the values each filter takes for this search. country picks the store's region, which changes the results; currency is separate, and both default to what the store gives the browser. ships_to is the store region the page is set to. A search without a match gives an empty list.

### How do I automatically search Eneba products on eneba.com?

Ask an AI agent connected to Reduck to run reduck/eneba.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/search-products

### Is there a eneba.com API to search Eneba products?

You do not need one. "Search Eneba products" drives the real eneba.com pages in a browser, so it works whether or not eneba.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: os, page, sort, limit, types, genres, country, regions, currency, platforms, price_max, price_min.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to eneba.com?

No. It only uses pages of eneba.com that are reachable without signing in.

### Does it change anything on eneba.com, or only read data?

It only reads. It looks things up on eneba.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eneba.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eneba.com/search-products
