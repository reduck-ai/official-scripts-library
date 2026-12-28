# List Cosmos Sport deals

Automatically list Cosmos Sport deals on cosmossport.gr. List the reduced products of the Greek sports shop Cosmos Sport (cosmossport.gr), one page at a time. By default it reads the shop's Sale page, where every product shows its price, its reference price and the discount. tabs gives the shop's other offer pages (outlet by gender or brand, last sizes, bundle offers), each with an id that tab takes; on those, the shop shows its outlet price with a label and mostly no earlier price, so list_price is null. Optional sort order, price range and filters, whose values come back with include_filters. A page with no product today, or a page past the last one, returns no deals. Prices are in euros.

- Site: cosmossport.gr
- Address: `reduck/cosmossport.gr/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cosmossport.gr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/list_deals
```

## Input

- `tab` (string, optional): An offer page of the shop, by its id from tabs (for example 47851-sale). Omit for the Sale page.
- `page` (integer, optional): Page of the list. has_next_page says when to stop.
- `sort` (string, optional): Sort order: position:asc (recommended, the default), date_add:desc (new arrivals), price:asc, price:desc, score:desc (most popular), discount:desc (largest discount first), discount:asc.
- `filters` (array, optional): Filters as group:value, for example "brand:nike", taken from filters of the same tab in the same language (run it with include_filters). Values of one group are alternatives; different groups all apply. A filter the page does not offer is refused.
- `language` (string, optional): Language of the site: Greek (el) or English (en). Filter values differ between the two.
- `page_size` (integer, optional): Products per page.
- `price_max` (integer, optional): Maximum price, in euros.
- `price_min` (integer, optional): Minimum price, in euros.
- `include_filters` (boolean, optional): Also return the filters that the site offers on this page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The shop's offer pages: its Sale page, then those of its offers menu.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `pages` (integer, optional)
- `total` (integer, optional)
- `filters` (array, optional): The filters the site offers on this page. Only with include_filters.
- `heading` (string | null, optional)

## FAQ

### What does "List Cosmos Sport deals" do?

List the reduced products of the Greek sports shop Cosmos Sport (cosmossport.gr), one page at a time. By default it reads the shop's Sale page, where every product shows its price, its reference price and the discount. tabs gives the shop's other offer pages (outlet by gender or brand, last sizes, bundle offers), each with an id that tab takes; on those, the shop shows its outlet price with a label and mostly no earlier price, so list_price is null. Optional sort order, price range and filters, whose values come back with include_filters. A page with no product today, or a page past the last one, returns no deals. Prices are in euros.

### How do I automatically list Cosmos Sport deals on cosmossport.gr?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/list_deals

### Is there a cosmossport.gr API to list Cosmos Sport deals?

You do not need one. "List Cosmos Sport deals" drives the real cosmossport.gr pages in a browser, so it works whether or not cosmossport.gr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters, language, page_size, price_max, price_min, include_filters.

### What does it return?

It returns tab, url, page, tabs, deals, pages, total, filters, heading, has_next_page.

### Do I need to be logged in to cosmossport.gr?

No. It only uses pages of cosmossport.gr that are reachable without signing in.

### Does it change anything on cosmossport.gr, or only read data?

It only reads. It looks things up on cosmossport.gr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cosmossport.gr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cosmossport.gr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cosmossport.gr/list_deals
