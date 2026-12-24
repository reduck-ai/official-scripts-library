# Search Instant Gaming products

Automatically search Instant Gaming products on instant-gaming.com. Search Instant Gaming's German store (game keys, DLC, gift cards) by free text, with the site's sort, platform filter and price range, one page of up to 60 results at a time. Pass country to see what the site sells to a shopper of that country: keys differ by region. Returns total_results, page, total_pages, currency and items (id, url, name, price, discount, images, platform, dlc, ships_to and the other product fields, null where a result card does not show them). ships_to is the country the page names. Prices are in the currency the site shows to the browser's address: euros from Germany, dollars from the United States. A search with no match returns an empty list. Pass page to read the next page; a page past the last one returns an empty list.

- Site: instant-gaming.com
- Address: `reduck/instant-gaming.com/search-products`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instant-gaming.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): The site's sort orders: best sellers, highest discount, price low to high, price high to low, newest release, oldest release, best reviews, worst reviews. Omit for the site's relevance order.
- `country` (string, optional): The shopper's country, as a two-letter code (DE, NL, GB, US): the site then lists the products it sells there. Omit for the country the site finds from the browser's address.
- `max_price` (number, optional)
- `min_price` (number, optional)
- `platforms` (array, optional): The site's system filter, by id: 1 is PC, 2 is Mac. Several ids keep products of any of them.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Instant Gaming products" do?

Search Instant Gaming's German store (game keys, DLC, gift cards) by free text, with the site's sort, platform filter and price range, one page of up to 60 results at a time. Pass country to see what the site sells to a shopper of that country: keys differ by region. Returns total_results, page, total_pages, currency and items (id, url, name, price, discount, images, platform, dlc, ships_to and the other product fields, null where a result card does not show them). ships_to is the country the page names. Prices are in the currency the site shows to the browser's address: euros from Germany, dollars from the United States. A search with no match returns an empty list. Pass page to read the next page; a page past the last one returns an empty list.

### How do I automatically search Instant Gaming products on instant-gaming.com?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/search-products

### Is there a instant-gaming.com API to search Instant Gaming products?

You do not need one. "Search Instant Gaming products" drives the real instant-gaming.com pages in a browser, so it works whether or not instant-gaming.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, max_price, min_price, platforms.

### What does it return?

It returns url, page, items, query, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to instant-gaming.com?

No. It only uses pages of instant-gaming.com that are reachable without signing in.

### Does it change anything on instant-gaming.com, or only read data?

It only reads. It looks things up on instant-gaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instant-gaming.com/search-products
