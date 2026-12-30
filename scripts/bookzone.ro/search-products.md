# Search Bookzone.ro products

Automatically search Bookzone.ro products on bookzone.ro. Search bookzone.ro, the Romanian online bookshop (books, book packages, gifts, toys, stationery), by title, author or ISBN, 32 results a page, with the shop's sort orders and its filters: price range in lei, single product or package, release date, publisher, author, language, year and brand. Returns the number of products the shop counts, the page count, has_next_page, the filters offered for this search (pass their ids back in filters) and, for each product, its id, link, name, price in lei, the producer's recommended price (PRP) when the card shows it, the coupon that lowers the price today (such as the extra discount of the shop's pop-up), pictures, badges, rating and the label "Stoc epuizat" when it is sold out. As on the site, a search keeps products from 0 to 1000 lei unless minPrice or maxPrice says otherwise. The cards show no delivery line, review count or delivery place: those fields are null, and Get Bookzone.ro product gives them. A search with no match returns an empty list; a page past the last one, or a filter the shop does not offer for the search, is refused. Texts are in Romanian.

- Site: bookzone.ro
- Address: `reduck/bookzone.ro/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bookzone.ro/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/search-products
```

## Input

- `query` (string, required): What to search: a title, an author, an ISBN, a kind of product (for example: harry potter).
- `page` (integer, optional): Page of results, 32 products each.
- `sort` (string, optional): The shop's sort order: relevanta (relevance), recomandate (recommended), cele-mai-vandute (best sellers), pret-crescator (price ascending), pret-descrescator (price descending), new-desc (newest), reducere (biggest discount), goodreads (Goodreads rating).
- `filters` (array, optional): Ids of filter values, from filters of an earlier call with the same query (for example 2619:arthur, a publisher). Values of one group are combined as alternatives.
- `maxPrice` (number, optional): Highest price, in lei. The shop's own default is 1000: raise it to see dearer products.
- `minPrice` (number, optional): Lowest price, in lei.
- `productType` (string, optional): single for one product (Produs individual), package for a promotional package (Pachet promotional). Omit for both.
- `releasedWithinDays` (integer, optional): Only products released in the last month, 3 months, 6 months or year.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Bookzone.ro products" do?

Search bookzone.ro, the Romanian online bookshop (books, book packages, gifts, toys, stationery), by title, author or ISBN, 32 results a page, with the shop's sort orders and its filters: price range in lei, single product or package, release date, publisher, author, language, year and brand. Returns the number of products the shop counts, the page count, has_next_page, the filters offered for this search (pass their ids back in filters) and, for each product, its id, link, name, price in lei, the producer's recommended price (PRP) when the card shows it, the coupon that lowers the price today (such as the extra discount of the shop's pop-up), pictures, badges, rating and the label "Stoc epuizat" when it is sold out. As on the site, a search keeps products from 0 to 1000 lei unless minPrice or maxPrice says otherwise. The cards show no delivery line, review count or delivery place: those fields are null, and Get Bookzone.ro product gives them. A search with no match returns an empty list; a page past the last one, or a filter the shop does not offer for the search, is refused. Texts are in Romanian.

### How do I automatically search Bookzone.ro products on bookzone.ro?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/search-products

### Is there a bookzone.ro API to search Bookzone.ro products?

You do not need one. "Search Bookzone.ro products" drives the real bookzone.ro pages in a browser, so it works whether or not bookzone.ro offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, maxPrice, minPrice, productType, releasedWithinDays.

### What does it return?

It returns url, page, items, query, filters, currency, page_count, total_count, has_next_page.

### Do I need to be logged in to bookzone.ro?

No. It only uses pages of bookzone.ro that are reachable without signing in.

### Does it change anything on bookzone.ro, or only read data?

It only reads. It looks things up on bookzone.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bookzone.ro/search-products
