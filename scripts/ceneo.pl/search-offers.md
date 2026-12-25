# Search Ceneo.pl offers

Automatically search Ceneo.pl offers on ceneo.pl. Search the Ceneo.pl price comparison (Poland) by free text, with the site's filters: category, the attribute filters of a category (brand, size, color and others), price range, only offers bought on Ceneo itself (Kup teraz), only super prices (products whose price dropped), and the sort order. Returns one page of 30 results: for each, the product id (the input of get-offers), name, link, picture, the price Ceneo shows in złoty and whether it is a "from" price, the lowest price of the last 30 days and the drop when the site shows them, the number of shops, user rating and review count, free delivery label, and characteristics. A sponsored result is the offer of one shop, marked, with that shop and its link. The answer also gives the total number of results, the related categories and the filters of the category, with their ids. For most searches the site chooses a category itself: category_id says which; pass it back to read the next pages, sort or filter within it. A search with no match, or a page past the last one, returns an empty list.

- Site: ceneo.pl
- Address: `reduck/ceneo.pl/search-offers`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ceneo.pl/search-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/search-offers
```

## Input

- `query` (string, required): Search words.
- `page` (integer, optional): Result page, 30 results a page. has_next_page says when to stop. Past page 1, pass the category_id of the first answer.
- `sort` (string, optional): Sort order, as the site offers it. Without category_id, another order than recommended searches all categories: accessories then come first by price.
- `buy_now` (boolean, optional): Only products that can be bought on Ceneo itself (Kup teraz).
- `filters` (array, optional): Filter ids from filter_groups of an earlier answer in the same category, for example p:Apple for the brand. One id per group: once a group has a value, the answer gives ids that hold both values. Needs category_id.
- `price_max` (integer | null, optional): Highest price, in złoty.
- `price_min` (integer | null, optional): Lowest price, in złoty.
- `category_id` (string | null, optional): Search inside this category: category_id, or an id of categories, from an earlier answer (for example Smartfony). Null searches everywhere, and the site then often chooses a category itself, which category_id in the answer says.
- `super_prices` (boolean, optional): Only super prices (Superceny): products whose lowest price is below that of the last 30 days.

## Output

- `url` (string, required): The result page on Ceneo.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): The currency of each price, as a code: PLN.
- `categories` (array, required): The categories the page proposes. Pass an id as category_id.
- `category_id` (string | null, required): The category the results are in. Null for all categories.
- `filter_groups` (array, required): The filters of the category, by group. Pass ids in filters, with category_id.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `heading` (string | null, optional): The title of the result page.
- `page_count` (integer, optional)
- `category_name` (string | null, optional)

## FAQ

### What does "Search Ceneo.pl offers" do?

Search the Ceneo.pl price comparison (Poland) by free text, with the site's filters: category, the attribute filters of a category (brand, size, color and others), price range, only offers bought on Ceneo itself (Kup teraz), only super prices (products whose price dropped), and the sort order. Returns one page of 30 results: for each, the product id (the input of get-offers), name, link, picture, the price Ceneo shows in złoty and whether it is a "from" price, the lowest price of the last 30 days and the drop when the site shows them, the number of shops, user rating and review count, free delivery label, and characteristics. A sponsored result is the offer of one shop, marked, with that shop and its link. The answer also gives the total number of results, the related categories and the filters of the category, with their ids. For most searches the site chooses a category itself: category_id says which; pass it back to read the next pages, sort or filter within it. A search with no match, or a page past the last one, returns an empty list.

### How do I automatically search Ceneo.pl offers on ceneo.pl?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/search-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/search-offers

### Is there a ceneo.pl API to search Ceneo.pl offers?

You do not need one. "Search Ceneo.pl offers" drives the real ceneo.pl pages in a browser, so it works whether or not ceneo.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, buy_now, filters, price_max, price_min, category_id, super_prices.

### What does it return?

It returns url, page, items, query, heading, currency, categories, page_count, category_id, category_name, filter_groups, has_next_page, total_results.

### Do I need to be logged in to ceneo.pl?

No. It only uses pages of ceneo.pl that are reachable without signing in.

### Does it change anything on ceneo.pl, or only read data?

It only reads. It looks things up on ceneo.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/search-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/search-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ceneo.pl/search-offers
