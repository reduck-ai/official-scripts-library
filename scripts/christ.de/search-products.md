# Search CHRIST products

Automatically search CHRIST products on christ.de. Search the German jeweller CHRIST (christ.de) for jewellery and watches by free text, with the shop's own sort, price range, "Online verfügbar" switch and filters (brand, gender, product type, colour, material, ring size and more). Returns one page of up to 60 products: id, url, name, brand, price in euros, price before the discount, badges, picture and rating, with the total number of results, has_next_page and the filters this search offers. For some words, such as a brand, the shop opens its page for them instead of a result list: the products of that page are returned. items is empty when the shop finds nothing, and message then gives its words. Refused with an error that says why: words that open a page without products (gift cards, for example), and a query with one of the characters % ; : + # ? or a backslash. A product card shows no voucher code, stock, delivery or review count: Get CHRIST product gives them, except for made-to-order wedding rings, whose url opens the shop's ring configurator.

- Site: christ.de
- Address: `reduck/christ.de/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/christ.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/christ.de/search-products
```

## Input

- `query` (string, required): Free-text search, best in German: a product type, a brand, a model or an article number (Tissot PRX, Goldring, 89147212).
- `page` (integer, optional): Result page, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Relevancy-desc (Beliebteste, the shop's default), Neu-desc (newest), Price-asc, Price-desc, AverageRating-desc (best rated), ProzentualerRabatt-desc (highest discount in percent).
- `limit` (integer, optional): How many products of the page to return, from its top.
- `filters` (array, optional): Filters of the shop as group:option, taken from filters of an earlier call with the same query, for example Marke:Fossil or geschlecht:Damen. Options of one group are alternatives; different groups all apply. One the search does not offer is refused.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.
- `available_online` (boolean, optional): True keeps only the products that can be ordered online now (the shop's switch Online verfügbar).

## Output

- `url` (string, required): The page the products were read from.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows. Null when it shows none.
- `message` (string | null, optional): What the shop says when it finds nothing.

## FAQ

### What does "Search CHRIST products" do?

Search the German jeweller CHRIST (christ.de) for jewellery and watches by free text, with the shop's own sort, price range, "Online verfügbar" switch and filters (brand, gender, product type, colour, material, ring size and more). Returns one page of up to 60 products: id, url, name, brand, price in euros, price before the discount, badges, picture and rating, with the total number of results, has_next_page and the filters this search offers. For some words, such as a brand, the shop opens its page for them instead of a result list: the products of that page are returned. items is empty when the shop finds nothing, and message then gives its words. Refused with an error that says why: words that open a page without products (gift cards, for example), and a query with one of the characters % ; : + # ? or a backslash. A product card shows no voucher code, stock, delivery or review count: Get CHRIST product gives them, except for made-to-order wedding rings, whose url opens the shop's ring configurator.

### How do I automatically search CHRIST products on christ.de?

Ask an AI agent connected to Reduck to run reduck/christ.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/search-products

### Is there a christ.de API to search CHRIST products?

You do not need one. "Search CHRIST products" drives the real christ.de pages in a browser, so it works whether or not christ.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min, available_online.

### What does it return?

It returns url, page, items, query, filters, message, has_next_page, total_results.

### Do I need to be logged in to christ.de?

No. It only uses pages of christ.de that are reachable without signing in.

### Does it change anything on christ.de, or only read data?

It only reads. It looks things up on christ.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/christ.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/christ.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/christ.de/search-products
