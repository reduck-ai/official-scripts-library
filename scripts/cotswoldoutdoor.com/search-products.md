# Search Cotswold Outdoor products

Automatically search Cotswold Outdoor products on cotswoldoutdoor.com. Search Cotswold Outdoor (cotswoldoutdoor.com, the UK outdoor clothing and equipment shop) by free-text query, with the shop's own sort orders, price range and filters. Returns one page of up to 48 product cards in page order, each with its name, brand, colour, price in pounds, price before a discount (RRP or the shop's former price), coupon, discount and other labels, rating, review count, sizes in stock, other colours and pictures. A product can appear once per colour. For a general word or a brand (tent, patagonia), the shop opens a category or brand page instead of results: its products are then returned, and url is that page. When the shop corrects a spelling, searched_for gives the words it used. No match gives an empty list. Set include_filters to get the filters the shop offers for this search. zipCode, a UK postcode, sets the place of the shop's store picker: stores then lists the nearest stores, with how many products of the search each has. Pass one of their ids as store_id to list only what that store has in stock. Cards show no stock line or delivery: Get Cotswold Outdoor product gives them.

- Site: cotswoldoutdoor.com
- Address: `reduck/cotswoldoutdoor.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cotswoldoutdoor.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/search-products
```

## Input

- `query` (string, required): Free-text search. A product code (B12AE90462) works too.
- `page` (integer, optional): Result page, of 48 cards. has_next_page says when to stop.
- `sort` (string, optional): Sort order: bestselling (the shop's default), price, date_first_online,desc (newest first), average_rating,desc (best rated first) or uk_v_saving_percentage,desc (highest discount first).
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): The shop's filters as group:value, for example uk_fh_gender:womens;unisex. Take them from filters of an earlier call with include_filters. Values of one group are alternatives; different groups all apply. For a group with min and max: group:[min;max].
- `zipCode` (string, optional): A UK postcode (LS1 4DY), set in the shop's store picker: stores then lists the nearest stores, with how many products of this search each has in stock, and ships_to names the place. The products listed stay the same: pass store_id to keep those of one store.
- `store_id` (integer, optional): Keep only the products in stock in this store, with the sizes it has. Take the id from stores of an earlier call with zipCode.
- `price_max` (number, optional): Maximum price, in pounds.
- `price_min` (number, optional): Minimum price, in pounds.
- `include_filters` (boolean, optional): Also return the filters the shop offers for this search, with their values.

## Output

- `url` (string, required): The page that lists these products: the search results, or the category or brand page the shop opens for this query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional): The name of the category or brand page the shop opened instead of results. Null for search results.
- `stores` (array | null, optional): The stores of the shop, nearest to zipCode first. Null without zipCode.
- `filters` (array | null, optional): The filters the shop offers for this search, when include_filters is set. Null otherwise.
- `searched_for` (string | null, optional): The words the shop searched instead of the query, when it corrected or shortened it. Null otherwise.

## FAQ

### What does "Search Cotswold Outdoor products" do?

Search Cotswold Outdoor (cotswoldoutdoor.com, the UK outdoor clothing and equipment shop) by free-text query, with the shop's own sort orders, price range and filters. Returns one page of up to 48 product cards in page order, each with its name, brand, colour, price in pounds, price before a discount (RRP or the shop's former price), coupon, discount and other labels, rating, review count, sizes in stock, other colours and pictures. A product can appear once per colour. For a general word or a brand (tent, patagonia), the shop opens a category or brand page instead of results: its products are then returned, and url is that page. When the shop corrects a spelling, searched_for gives the words it used. No match gives an empty list. Set include_filters to get the filters the shop offers for this search. zipCode, a UK postcode, sets the place of the shop's store picker: stores then lists the nearest stores, with how many products of the search each has. Pass one of their ids as store_id to list only what that store has in stock. Cards show no stock line or delivery: Get Cotswold Outdoor product gives them.

### How do I automatically search Cotswold Outdoor products on cotswoldoutdoor.com?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/search-products

### Is there a cotswoldoutdoor.com API to search Cotswold Outdoor products?

You do not need one. "Search Cotswold Outdoor products" drives the real cotswoldoutdoor.com pages in a browser, so it works whether or not cotswoldoutdoor.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, store_id, price_max, price_min, include_filters.

### What does it return?

It returns url, page, items, query, title, stores, filters, currency, searched_for, has_next_page, total_results.

### Do I need to be logged in to cotswoldoutdoor.com?

No. It only uses pages of cotswoldoutdoor.com that are reachable without signing in.

### Does it change anything on cotswoldoutdoor.com, or only read data?

It only reads. It looks things up on cotswoldoutdoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cotswoldoutdoor.com/search-products
