# Search Gumtree ads

Automatically search Gumtree ads on gumtree.com. Search the ads of Gumtree UK by free text, with Gumtree's own filters: category, location and distance, price range, sort order and the attribute filters of the results page (seller type, condition, colour, delivery available...). Returns one page of results (about 30 ads): the total Gumtree counts, the number of pages, and each ad with its id, link, title, price in pounds, pictures, delivery or collection tag, condition, location, time since posting, short description and details. Gumtree can narrow a search to its main category on its own. When nothing matches, items is empty and no_results_message gives Gumtree's message; the ads Gumtree then suggests from outside the search are not returned.

- Site: gumtree.com
- Address: `reduck/gumtree.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gumtree.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gumtree.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in Gumtree's search box.
- `page` (integer, optional): Result page. has_next_page says when to stop (Gumtree shows at most 50 pages).
- `sort` (string, optional): Sort order: relevance (most relevant first, the default), date (most recent first), price_lowest_first, price_highest_first, distance (nearest first).
- `filters` (array, optional): Attribute filters of the results page, each as key:value as Gumtree writes them in its links, e.g. "seller_type:private", "common_for_sale_condition:as_good_as_new", "deliveredNationwide:true".
- `category` (string, optional): Category slug as Gumtree writes it in its links, e.g. "for-sale", "iphone", "cars", "other-toys". Default all.
- `distance` (number, optional): Radius in miles around location (1000 is nationwide).
- `location` (string, optional): Place slug or postcode Gumtree searches around, e.g. "uk", "london", "manchester", "SW1A 1AA". Default the whole United Kingdom.
- `max_price` (number, optional): Maximum price in pounds.
- `min_price` (number, optional): Minimum price in pounds.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): GBP: Gumtree UK prices are in pounds.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of ads Gumtree counts for the search.
- `number_of_pages` (integer | null, required)
- `no_results_message` (string | null, required): Gumtree's message when nothing matches; null when there are results.
- `category` (string | null, optional): The category Gumtree searched in, as its slug (Gumtree can narrow the search to its main category).

## FAQ

### What does "Search Gumtree ads" do?

Search the ads of Gumtree UK by free text, with Gumtree's own filters: category, location and distance, price range, sort order and the attribute filters of the results page (seller type, condition, colour, delivery available...). Returns one page of results (about 30 ads): the total Gumtree counts, the number of pages, and each ad with its id, link, title, price in pounds, pictures, delivery or collection tag, condition, location, time since posting, short description and details. Gumtree can narrow a search to its main category on its own. When nothing matches, items is empty and no_results_message gives Gumtree's message; the ads Gumtree then suggests from outside the search are not returned.

### How do I automatically search Gumtree ads on gumtree.com?

Ask an AI agent connected to Reduck to run reduck/gumtree.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gumtree.com/search-products

### Is there a gumtree.com API to search Gumtree ads?

You do not need one. "Search Gumtree ads" drives the real gumtree.com pages in a browser, so it works whether or not gumtree.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, category, distance, location, max_price, min_price.

### What does it return?

It returns url, page, items, query, category, currency, has_next_page, total_results, number_of_pages, no_results_message.

### Do I need to be logged in to gumtree.com?

No. It only uses pages of gumtree.com that are reachable without signing in.

### Does it change anything on gumtree.com, or only read data?

It only reads. It looks things up on gumtree.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gumtree.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gumtree.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gumtree.com/search-products
