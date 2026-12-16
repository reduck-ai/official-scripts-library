# Search Slickdeals deals

Automatically search Slickdeals deals on slickdeals.net. Search the deals posted on Slickdeals by keyword, with the site's own filters, and get up to 40 deals a page.

- Site: slickdeals.net
- Address: `reduck/slickdeals.net/search-products`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Use it to find a deal on a product or from a store. You can filter by rating, date, discount, price, category, store and brand, and hide expired deals. Each deal has its title, price, list price, discount, store, votes and link. Without a date, the search covers the past 3 years. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slickdeals.net/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/search-products
```

## Input

- `query` (string, required): Words to search for.
- `date` (integer, optional): Posted in the last 1, 7, 30, 90, 365 or 1095 days, or -1 for all time.
- `page` (integer, optional): Result page, 40 deals a page. total_pages says how many there are.
- `sort` (string, optional): Sort order: relevance (the default), recent (newest first), popular (most votes first), price_low, price_high.
- `brands` (array, optional): Brand ids, from filters (group Brands) of an earlier answer.
- `rating` (string, optional): Only fire deals, frontpage deals, popular deals, or deals with at least that many thumbs up.
- `stores` (array, optional): Store ids, from filters (group Stores) of an earlier answer, or store_id of a deal (Amazon is 1).
- `discount` (integer, optional): Only deals with at least this discount, in percent.
- `price_max` (number, optional): Highest price, in US dollars.
- `price_min` (number, optional): Lowest price, in US dollars.
- `categories` (array, optional): Category ids, from filters (group Categories) of an earlier answer.
- `hide_expired` (boolean, optional): Leave out the deals marked expired.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters the site offers for this search, with the deals each one holds.
- `total_pages` (integer | null, optional)
- `result_count` (integer | null, optional): Deals that match, as the site counts them (it stops counting at 1,000).

## FAQ

### What does "Search Slickdeals deals" do?

Search the deals posted on Slickdeals (the US deal community) by keyword, with the site's own filters: sort order, rating (fire, frontpage, popular, thumbs), date posted, discount, price range, categories, stores, brands, and hide expired deals. Returns one page of up to 40 deals: for each, its id (the input of Get Slickdeals deal), name, extra info such as shipping, link, picture, price and list price as posted, discount, store, votes, comment and view counts, dates, author, and whether it is a fire, frontpage or popular deal, expired, or has a rebate. Also returns the result count, the page count and the filters of the search with their ids and counts (the inputs of categories, stores and brands). Without date, Slickdeals searches the past 3 years. A search with no match returns an empty list. Expired deals are listed unless hide_expired is set: check is_expired.

### How do I automatically search Slickdeals deals on slickdeals.net?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/search-products

### Is there a slickdeals.net API to search Slickdeals deals?

You do not need one. "Search Slickdeals deals" drives the real slickdeals.net pages in a browser, so it works whether or not slickdeals.net offers an API for this.

### What information do I need to provide?

Required: query. Optional: date, page, sort, brands, rating, stores, discount, price_max, price_min, categories, hide_expired.

### What does it return?

It returns url, page, items, query, filters, total_pages, result_count.

### Do I need to be logged in to slickdeals.net?

No. It only uses pages of slickdeals.net that are reachable without signing in.

### Does it change anything on slickdeals.net, or only read data?

It only reads. It looks things up on slickdeals.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slickdeals.net/search-products
