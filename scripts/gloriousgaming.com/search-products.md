# Search Glorious Gaming products

Automatically search Glorious Gaming products on gloriousgaming.com. Search the US store of gloriousgaming.com (Glorious mice, keyboards, headsets, mouse pads and accessories) by free text, 30 results a page. Returns the total count, the products (handle, URL, name, price and its upper bound when variants differ, the price before a discount when the card strikes one through, currency, images, badge, colours, product type, whether it is for sale) and the filters the site offers for this search (availability, product type, colour, connectivity, size…), each value with the string to pass back in filters. Pass next_cursor back as cursor for the next page; it is null on the last page. A search with no match returns an empty list. Prices are in US dollars.

- Site: gloriousgaming.com
- Address: `reduck/gloriousgaming.com/search-products`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gloriousgaming.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "wireless mouse".
- `sort` (string, optional): Order of the results. Omit for the site's own order.
- `cursor` (string, optional): next_cursor of the previous page.
- `filters` (array, optional): Values from the filters of an earlier search (their value field), e.g. {"available":true}.

## Output

- `items` (array, required)
- `url` (string, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `next_cursor` (string | null, optional)
- `total_count` (integer | null, optional)

## FAQ

### What does "Search Glorious Gaming products" do?

Search the US store of gloriousgaming.com (Glorious mice, keyboards, headsets, mouse pads and accessories) by free text, 30 results a page. Returns the total count, the products (handle, URL, name, price and its upper bound when variants differ, the price before a discount when the card strikes one through, currency, images, badge, colours, product type, whether it is for sale) and the filters the site offers for this search (availability, product type, colour, connectivity, size…), each value with the string to pass back in filters. Pass next_cursor back as cursor for the next page; it is null on the last page. A search with no match returns an empty list. Prices are in US dollars.

### How do I automatically search Glorious Gaming products on gloriousgaming.com?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/search-products

### Is there a gloriousgaming.com API to search Glorious Gaming products?

You do not need one. "Search Glorious Gaming products" drives the real gloriousgaming.com pages in a browser, so it works whether or not gloriousgaming.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, filters.

### What does it return?

It returns url, items, query, filters, currency, next_cursor, total_count.

### Do I need to be logged in to gloriousgaming.com?

No. It only uses pages of gloriousgaming.com that are reachable without signing in.

### Does it change anything on gloriousgaming.com, or only read data?

It only reads. It looks things up on gloriousgaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gloriousgaming.com/search-products
