# Search bkmkitap.com products

Automatically search bkmkitap.com products on bkmkitap.com. Search bkmkitap.com, a Turkish shop of books, stationery and toys, by title, author, publisher or ISBN, with the shop's own sort orders and filters (category, author, publisher, price band, rating, in stock, reduced). Returns one page of 20 results with the total found: name, link, price in Turkish lira, price before the discount, discount in percent, picture, author, publisher, ISBN or product code, rating and number of reviews. availability is "Tükendi" for a product that is sold out, and null otherwise, as the shop shows no stock line for a product it can sell. Also returns the filters the shop offers for this search, whose values the filter inputs take, and corrected_query when the shop searched another spelling. The shop has no delivery place to choose, and its results show no delivery line or price and no condition: these fields are null. A search with no match returns an empty list, and so does a page past the last one.

- Site: bkmkitap.com
- Address: `reduck/bkmkitap.com/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bkmkitap.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/search-products
```

## Input

- `query` (string, required): What to search: a title, an author, a publisher, an ISBN or any words.
- `page` (integer, optional): Result page, 20 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: onerilen (recommended), cok-satan (best sellers, the shop's default), yeni (newest), ucuz (price, low to high), pahali (price, high to low), alfabetik (A to Z), begenilen (best rated), indirim (highest discount), cok-goruntulenen (most viewed).
- `authors` (array, optional): Keep these authors: values of the model filter, from filters of an earlier call, for example Orhan Pamuk.
- `in_stock` (boolean, optional): True keeps only the products in stock.
- `categories` (array, optional): Keep these categories: values of the category filter, from filters of an earlier call, for example Roman.
- `discounted` (boolean, optional): True keeps only the reduced products.
- `min_rating` (integer, optional): Keep the products rated this many stars or more.
- `publishers` (array, optional): Keep these publishers or brands: values of the brand filter, from filters of an earlier call, for example Can Yayınları.
- `price_ranges` (array, optional): Keep these price bands in Turkish lira: values of the price filter, from filters of an earlier call, for example 100-200 or 500-. The shop takes only the bands it offers; another one is refused.

## Output

- `url` (string, required)
- `page` (integer, required)
- `sort` (string | null, required): The sort order the shop applied.
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the shop offers for this search.
- `currency` (string, required): ISO 4217 code of every price.
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `corrected_query` (string | null, required): The spelling the shop searched instead of query. Null when it searched query.

## FAQ

### What does "Search bkmkitap.com products" do?

Search bkmkitap.com, a Turkish shop of books, stationery and toys, by title, author, publisher or ISBN, with the shop's own sort orders and filters (category, author, publisher, price band, rating, in stock, reduced). Returns one page of 20 results with the total found: name, link, price in Turkish lira, price before the discount, discount in percent, picture, author, publisher, ISBN or product code, rating and number of reviews. availability is "Tükendi" for a product that is sold out, and null otherwise, as the shop shows no stock line for a product it can sell. Also returns the filters the shop offers for this search, whose values the filter inputs take, and corrected_query when the shop searched another spelling. The shop has no delivery place to choose, and its results show no delivery line or price and no condition: these fields are null. A search with no match returns an empty list, and so does a page past the last one.

### How do I automatically search bkmkitap.com products on bkmkitap.com?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/search-products

### Is there a bkmkitap.com API to search bkmkitap.com products?

You do not need one. "Search bkmkitap.com products" drives the real bkmkitap.com pages in a browser, so it works whether or not bkmkitap.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, authors, in_stock, categories, discounted, min_rating, publishers, price_ranges.

### What does it return?

It returns url, page, sort, items, query, filters, currency, has_next_page, total_results, corrected_query.

### Do I need to be logged in to bkmkitap.com?

No. It only uses pages of bkmkitap.com that are reachable without signing in.

### Does it change anything on bkmkitap.com, or only read data?

It only reads. It looks things up on bkmkitap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bkmkitap.com/search-products
