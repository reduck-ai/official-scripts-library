# Search ba&sh products

Automatically search ba&sh products on ba-sh.com. Search the ba&sh shop (ba-sh.com) by free text, with the shop's own filters (size, colour, family, sleeves, collar, material, price) and sort orders. Returns one page of up to 60 products, each with its name, link, price, price before the discount, discount, pictures and badges, plus the total and the filters the shop offers for these results. Two colours of one product are two results. total_results is the shop's own count, which can include a few pictures of looks that are not products. availability is the stock label of a card (sold out, last pieces), and null on a card that shows none. A card shows no delivery line, sizes or rating: Get ba&sh product gives the sizes in stock and the delivery line. For some words the shop opens a category or a product in place of results: the products of that page are then returned, and url gives its address. country sets the delivery country, which changes the store, its prices, its currency and its language. An empty list means that the shop has no match.

- Site: ba-sh.com
- Address: `reduck/ba-sh.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ba-sh.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/search-products
```

## Input

- `query` (string, required): Free-text search query, in the language of the store (French by default).
- `page` (integer, optional): Page of results, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop. Omit for its default order.
- `limit` (integer, optional): The most products to return from the page.
- `country` (string, optional): Country code of the delivery country (FR by default), from those of the shop's country picker, for example DE, GB, US or JP.
- `price_max` (number, optional): Maximum price, in the currency of the store.
- `price_min` (number, optional): Minimum price, in the currency of the store.
- `refinements` (array, optional): Filters of the shop, each as group:value taken from refinements of an earlier call for the same query and country, for example size:1 or colorERP:noir. All of them apply together.

## Output

- `url` (string, required): The page the shop opened for the search.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `title` (string | null, optional)
- `refinements` (array, optional): The filters the shop offers for these results. Pass one back as id:value.

## FAQ

### What does "Search ba&sh products" do?

Search the ba&sh shop (ba-sh.com) by free text, with the shop's own filters (size, colour, family, sleeves, collar, material, price) and sort orders. Returns one page of up to 60 products, each with its name, link, price, price before the discount, discount, pictures and badges, plus the total and the filters the shop offers for these results. Two colours of one product are two results. total_results is the shop's own count, which can include a few pictures of looks that are not products. availability is the stock label of a card (sold out, last pieces), and null on a card that shows none. A card shows no delivery line, sizes or rating: Get ba&sh product gives the sizes in stock and the delivery line. For some words the shop opens a category or a product in place of results: the products of that page are then returned, and url gives its address. country sets the delivery country, which changes the store, its prices, its currency and its language. An empty list means that the shop has no match.

### How do I automatically search ba&sh products on ba-sh.com?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/search-products

### Is there a ba-sh.com API to search ba&sh products?

You do not need one. "Search ba&sh products" drives the real ba-sh.com pages in a browser, so it works whether or not ba-sh.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, title, refinements, has_next_page, total_results.

### Do I need to be logged in to ba-sh.com?

No. It only uses pages of ba-sh.com that are reachable without signing in.

### Does it change anything on ba-sh.com, or only read data?

It only reads. It looks things up on ba-sh.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ba-sh.com/search-products
