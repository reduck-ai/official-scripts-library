# Search CHECK24 products

Automatically search CHECK24 products on check24.de. Search the CHECK24 price comparison (preisvergleich.check24.de, Germany) by free text, with its sort orders, a price range in euros, the condition of used products and the filters it offers for the search (brand, category, shop, features). CHECK24 compares the offers of shops: price is the lowest total price among them, and Get CHECK24 product lists the offers with their shops. Returns one page of 24 products: id and link (which Get CHECK24 product takes), name, brand, category, price, struck-through price and saving when the card shows them (against the average best price of the last 90 days), unit price, picture, rating, review count, CHECK24's product score, condition when the price is for a used product, delivery line, badges and number of variants; with the total count, page count and has_next_page. Set include_filters to get the filters of the search with their counts, and pass one back in refinements. A word that names a category (for example "kopfhörer") opens that category: url and title then name it, and the items are its products. CHECK24 can narrow a search on its own, for example to the brand it names. no_exact_match is true when it found only similar products. No match, or a page past the last one, gives an empty list; message gives the site's words when it refuses a word such as "gutschein". A card shows no voucher code, shipping cost or delivery place, so these are null: price already includes shipping within Germany. Texts are in German.

- Site: check24.de
- Address: `reduck/check24.de/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/check24.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/check24.de/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 24 products each.
- `sort` (string, optional): Sort order: relevance (the default of a search), popularity (the default of a category), score_desc (best product score), price_asc (lowest price).
- `condition` (string, optional): Only products sold used, in this condition or better; price is then the one of the used offer.
- `min_score` (integer, optional): Only products with at least this product score, out of 10.
- `price_max` (number, optional): Highest price, in euros, shipping included.
- `price_min` (number, optional): Lowest price, in euros, shipping included.
- `deals_only` (boolean, optional): Only the products CHECK24 marks as deals.
- `refinements` (array, optional): Filters as group:value, from filters of an earlier run, e.g. "manufacturer:Sony", "category.name:Smartphones" or "filters.Farbe:Schwarz". Values of one group are alternatives; different groups all apply.
- `include_filters` (boolean, optional): Also return the filters CHECK24 offers for this search.
- `test_winners_only` (boolean, optional): Only test winners (Testsieger).

## Output

- `url` (string, required): The page CHECK24 opened for the search.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional)
- `filters` (array, optional): The filters of this search, with include_filters.
- `message` (string | null, optional): The site's words when it shows a message in place of results.
- `page_count` (integer, optional)
- `no_exact_match` (boolean, optional)

## FAQ

### What does "Search CHECK24 products" do?

Search the CHECK24 price comparison (preisvergleich.check24.de, Germany) by free text, with its sort orders, a price range in euros, the condition of used products and the filters it offers for the search (brand, category, shop, features). CHECK24 compares the offers of shops: price is the lowest total price among them, and Get CHECK24 product lists the offers with their shops. Returns one page of 24 products: id and link (which Get CHECK24 product takes), name, brand, category, price, struck-through price and saving when the card shows them (against the average best price of the last 90 days), unit price, picture, rating, review count, CHECK24's product score, condition when the price is for a used product, delivery line, badges and number of variants; with the total count, page count and has_next_page. Set include_filters to get the filters of the search with their counts, and pass one back in refinements. A word that names a category (for example "kopfhörer") opens that category: url and title then name it, and the items are its products. CHECK24 can narrow a search on its own, for example to the brand it names. no_exact_match is true when it found only similar products. No match, or a page past the last one, gives an empty list; message gives the site's words when it refuses a word such as "gutschein". A card shows no voucher code, shipping cost or delivery place, so these are null: price already includes shipping within Germany. Texts are in German.

### How do I automatically search CHECK24 products on check24.de?

Ask an AI agent connected to Reduck to run reduck/check24.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/search-products

### Is there a check24.de API to search CHECK24 products?

You do not need one. "Search CHECK24 products" drives the real check24.de pages in a browser, so it works whether or not check24.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, condition, min_score, price_max, price_min, deals_only, refinements, include_filters, test_winners_only.

### What does it return?

It returns url, page, items, query, title, filters, message, page_count, has_next_page, total_results, no_exact_match.

### Do I need to be logged in to check24.de?

No. It only uses pages of check24.de that are reachable without signing in.

### Does it change anything on check24.de, or only read data?

It only reads. It looks things up on check24.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/check24.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/check24.de/search-products
