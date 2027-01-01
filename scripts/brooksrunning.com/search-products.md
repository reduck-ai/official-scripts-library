# Search Brooks Running products

Automatically search Brooks Running products on brooksrunning.com. Search the Brooks Running store by free text, with its sort orders and its filters (gender, size, width, color, support, cushion, price, rating and more). Returns one page of results: each product with its link, name, price, price before a discount, discount label, currency, picture, badge, colors, rating and review count, plus the total count and the filters and sort orders the store offers for this search. The price is the one of the color the card shows: another color can cost more. country opens the store of another country, in its currency and language; the error for a country without a store lists those that have one. The store answers most unknown words with products it finds close, not with an empty list. A page past the last one gives an empty list. For some words, such as sale, the store opens a category page: its products are returned, and url says which page it is. A word that opens a page without products, such as returns, is refused with the address of that page.

- Site: brooksrunning.com
- Address: `reduck/brooksrunning.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksrunning.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/search-products
```

## Input

- `query` (string, required): The words to search for. The store's search box takes 50 characters.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, by its id from sorts of an earlier search. In the US store: relevance-descending (Recommended for you, the default), sort_newArrival-descending (New Arrivals), sort_bestSeller-descending (Best Sellers), turntoAverageRating-descending (Customer Top Rated), price_USD-descending, price_USD-ascending, sort_bestInventory-descending. One the store does not offer is refused.
- `limit` (integer, optional): Results a page. The store shows 24.
- `country` (string, optional): The country to deliver to, as a code (GB). Its store is opened, in its currency and language. Default US.
- `refinements` (array, optional): Filters as attribute=value, from the filters of an earlier search, for example gender=womens or primaryColor=Black. Values of one attribute are alternatives; different attributes all apply.

## Output

- `url` (string, required): The page read. It is a category page when the store sends the words there.
- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `sorts` (array, optional)
- `title` (string | null, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `ships_to` (string | null, optional): The country the store's location picker marks.
- `announcements` (array, optional): The messages of the bar above the menu, for example Members get free shipping.
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional): The count the page shows. Null on a page past the last one.

## FAQ

### What does "Search Brooks Running products" do?

Search the Brooks Running store by free text, with its sort orders and its filters (gender, size, width, color, support, cushion, price, rating and more). Returns one page of results: each product with its link, name, price, price before a discount, discount label, currency, picture, badge, colors, rating and review count, plus the total count and the filters and sort orders the store offers for this search. The price is the one of the color the card shows: another color can cost more. country opens the store of another country, in its currency and language; the error for a country without a store lists those that have one. The store answers most unknown words with products it finds close, not with an empty list. A page past the last one gives an empty list. For some words, such as sale, the store opens a category page: its products are returned, and url says which page it is. A word that opens a page without products, such as returns, is refused with the address of that page.

### How do I automatically search Brooks Running products on brooksrunning.com?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/search-products

### Is there a brooksrunning.com API to search Brooks Running products?

You do not need one. "Search Brooks Running products" drives the real brooksrunning.com pages in a browser, so it works whether or not brooksrunning.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, refinements.

### What does it return?

It returns url, page, items, query, sorts, title, filters, currency, ships_to, announcements, has_next_page, total_results.

### Do I need to be logged in to brooksrunning.com?

No. It only uses pages of brooksrunning.com that are reachable without signing in.

### Does it change anything on brooksrunning.com, or only read data?

It only reads. It looks things up on brooksrunning.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksrunning.com/search-products
