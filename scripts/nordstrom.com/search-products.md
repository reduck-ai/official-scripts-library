# Search Nordstrom products

Automatically search Nordstrom products on nordstrom.com. Search Nordstrom.com (US store) by keyword, one page of about 72 results at a time, sorted as the site offers (Featured, CustomerRating, PriceHighToLow, PriceLowToHigh, Newest, PercentOff). Each item gives its id and URL (which Get Nordstrom product takes), brand and title, price (the low end of a range across colours and sizes) and the high end, the struck-through previous price when shown, the largest percent off, the pictures of the colour shown, rating and review count, the shipping and pickup lines as the card writes them, badge codes (NEW_MARKDOWN, LIMITED_TIME_SAVINGS…) and whether it is sponsored. Prices are in US dollars. has_next_page is false on the last page; a search with no match returns an empty list.

- Site: nordstrom.com
- Address: `reduck/nordstrom.com/search-products`
- Updated: 2026-12-14 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nordstrom.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, about 72 organic results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: the site's own (Featured).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `page_count` (integer | null, optional)
- `sort_options` (array, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Nordstrom products" do?

Search Nordstrom.com (US store) by keyword, one page of about 72 results at a time, sorted as the site offers (Featured, CustomerRating, PriceHighToLow, PriceLowToHigh, Newest, PercentOff). Each item gives its id and URL (which Get Nordstrom product takes), brand and title, price (the low end of a range across colours and sizes) and the high end, the struck-through previous price when shown, the largest percent off, the pictures of the colour shown, rating and review count, the shipping and pickup lines as the card writes them, badge codes (NEW_MARKDOWN, LIMITED_TIME_SAVINGS…) and whether it is sponsored. Prices are in US dollars. has_next_page is false on the last page; a search with no match returns an empty list.

### How do I automatically search Nordstrom products on nordstrom.com?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/search-products

### Is there a nordstrom.com API to search Nordstrom products?

You do not need one. "Search Nordstrom products" drives the real nordstrom.com pages in a browser, so it works whether or not nordstrom.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, sort, items, query, currency, page_count, sort_options, has_next_page, total_results.

### Do I need to be logged in to nordstrom.com?

No. It only uses pages of nordstrom.com that are reachable without signing in.

### Does it change anything on nordstrom.com, or only read data?

It only reads. It looks things up on nordstrom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nordstrom.com/search-products
