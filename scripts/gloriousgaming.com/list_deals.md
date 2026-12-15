# List Glorious Gaming deals

Automatically list Glorious Gaming deals on gloriousgaming.com. List the products of the Sale page of gloriousgaming.com's US store (Glorious Deals), 30 a page: each product's handle, URL, name, sale price and its upper bound when variants differ, the price before the discount (struck through on the page), currency, images, badge (for example Best Seller or Low Stock), colours, product type and whether it is for sale. Optional: the site's sort and filters (availability, product type, colour, connectivity…), each filter value given with the string to pass back in filters. Returns the deals pages found (tabs) and the filters of this view. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in US dollars. A product with no price before a discount has list_price null.

- Site: gloriousgaming.com
- Address: `reduck/gloriousgaming.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gloriousgaming.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs. Omit for the Sale page.
- `sort` (string, optional): Order of the products. Omit for the site's own order (featured).
- `cursor` (string, optional): next_cursor of the previous page.
- `filters` (array, optional): Values from filters of an earlier call (their value field), e.g. {"available":true}.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `title` (string | null, optional)
- `filters` (array, optional)
- `currency` (string | null, optional)
- `next_cursor` (string | null, optional)

## FAQ

### What does "List Glorious Gaming deals" do?

List the products of the Sale page of gloriousgaming.com's US store (Glorious Deals), 30 a page: each product's handle, URL, name, sale price and its upper bound when variants differ, the price before the discount (struck through on the page), currency, images, badge (for example Best Seller or Low Stock), colours, product type and whether it is for sale. Optional: the site's sort and filters (availability, product type, colour, connectivity…), each filter value given with the string to pass back in filters. Returns the deals pages found (tabs) and the filters of this view. Pass next_cursor back as cursor for the next page; it is null on the last page. Prices are in US dollars. A product with no price before a discount has list_price null.

### How do I automatically list Glorious Gaming deals on gloriousgaming.com?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/list_deals

### Is there a gloriousgaming.com API to list Glorious Gaming deals?

You do not need one. "List Glorious Gaming deals" drives the real gloriousgaming.com pages in a browser, so it works whether or not gloriousgaming.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters.

### What does it return?

It returns tab, url, tabs, deals, title, filters, currency, next_cursor.

### Do I need to be logged in to gloriousgaming.com?

No. It only uses pages of gloriousgaming.com that are reachable without signing in.

### Does it change anything on gloriousgaming.com, or only read data?

It only reads. It looks things up on gloriousgaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gloriousgaming.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gloriousgaming.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gloriousgaming.com/list_deals
