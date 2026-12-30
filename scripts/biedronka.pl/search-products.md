# Search Biedronka products

Automatically search Biedronka products on biedronka.pl. Search the online shop of Biedronka (home.biedronka.pl, the "Sklep online" of biedronka.pl) by free text, with the shop's own sort orders and filters: category, brand and other refinements, price range. Returns one page of results in items: id, name, url, brand, price in złoty, coupon, the crossed-out price with the label that says what it is (often the lowest price of the last 30 days), discount and promotion badges, picture, stock text when the card shows one, and free delivery. coupon is what the shopper must do to pay less than price, never taken off it: type a code once signed in, or buy several; get-product gives its full condition. An offer that only lowers another product is in badges alone. Also returns the total, and the categories and refinements the shop offers for this search. The shop shows no ratings, and delivers in Poland at one price list, with no place to choose. The weekly offers sold only in the stores are not in this search. A search for a product number opens that product, which is then the only item.

- Site: biedronka.pl
- Address: `reduck/biedronka.pl/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biedronka.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/search-products
```

## Input

- `query` (string, required): Free-text search query, in Polish as the shop is (for example patelnia).
- `page` (integer, optional): Result page, of limit products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order. The shop's default for a search is Promotions first; best-matches is by relevance. The shop puts unavailable products last.
- `limit` (integer, optional): Products per page. The shop shows 24.
- `category` (string, optional): Keep to one category, by its id from categories of the same search (for example kuchnia or kuchnia/gotowanie).
- `price_max` (number, optional): Maximum price, in złoty.
- `price_min` (number, optional): Minimum price, in złoty.
- `refinements` (array, optional): Filters as group:value, from refinements of the same search, for example brand:TEFAL. Values of one group are alternatives; different groups all apply. The case counts.

## Output

- `url` (string, required): The page the search ended on.
- `page` (integer, required)
- `sort` (string | null, required): The sort order the page applied. Null when the search opened a product.
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the shop counts for this search.
- `currency` (string, required)
- `categories` (array, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Biedronka products" do?

Search the online shop of Biedronka (home.biedronka.pl, the "Sklep online" of biedronka.pl) by free text, with the shop's own sort orders and filters: category, brand and other refinements, price range. Returns one page of results in items: id, name, url, brand, price in złoty, coupon, the crossed-out price with the label that says what it is (often the lowest price of the last 30 days), discount and promotion badges, picture, stock text when the card shows one, and free delivery. coupon is what the shopper must do to pay less than price, never taken off it: type a code once signed in, or buy several; get-product gives its full condition. An offer that only lowers another product is in badges alone. Also returns the total, and the categories and refinements the shop offers for this search. The shop shows no ratings, and delivers in Poland at one price list, with no place to choose. The weekly offers sold only in the stores are not in this search. A search for a product number opens that product, which is then the only item.

### How do I automatically search Biedronka products on biedronka.pl?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/search-products

### Is there a biedronka.pl API to search Biedronka products?

You do not need one. "Search Biedronka products" drives the real biedronka.pl pages in a browser, so it works whether or not biedronka.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, category, price_max, price_min, refinements.

### What does it return?

It returns url, page, sort, items, query, total, currency, categories, refinements, has_next_page.

### Do I need to be logged in to biedronka.pl?

No. It only uses pages of biedronka.pl that are reachable without signing in.

### Does it change anything on biedronka.pl, or only read data?

It only reads. It looks things up on biedronka.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biedronka.pl/search-products
