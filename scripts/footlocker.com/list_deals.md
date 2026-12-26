# List Foot Locker deals

Automatically list Foot Locker deals on footlocker.com. Lists the products of the Sale of Foot Locker US (www.footlocker.com), one page of up to 48 at a time: for each product its id, name, link, picture, color, price and price before the discount in USD, rating, review count and badges. Without tab it reads all the sale; tabs lists the sale pages of the site menu (men, women, kids, shoes, clothing, brands, under a price): pass an id from tabs as tab to read that page only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page. An empty list means the page has no reduced product today.

- Site: footlocker.com
- Address: `reduck/footlocker.com/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.com/list_deals
```

## Input

- `tab` (string, optional): An id from tabs of an earlier call, for example mens/shoes. Without it, all the sale.
- `limit` (integer, optional): How many products of the page to return.
- `cursor` (string, optional): next_cursor of an earlier call with the same tab.

## Output

- `tab` (string | null, required): The tab read; null for all the sale.
- `page` (integer, required)
- `tabs` (array, required): The sale pages of the site menu.
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `page_count` (integer, required)
- `next_cursor` (string | null, required)

## FAQ

### What does "List Foot Locker deals" do?

Lists the products of the Sale of Foot Locker US (www.footlocker.com), one page of up to 48 at a time: for each product its id, name, link, picture, color, price and price before the discount in USD, rating, review count and badges. Without tab it reads all the sale; tabs lists the sale pages of the site menu (men, women, kids, shoes, clothing, brands, under a price): pass an id from tabs as tab to read that page only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page. An empty list means the page has no reduced product today.

### How do I automatically list Foot Locker deals on footlocker.com?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/list_deals

### Is there a footlocker.com API to list Foot Locker deals?

You do not need one. "List Foot Locker deals" drives the real footlocker.com pages in a browser, so it works whether or not footlocker.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor.

### What does it return?

It returns tab, page, tabs, deals, total, currency, page_count, next_cursor.

### Do I need to be logged in to footlocker.com?

No. It only uses pages of footlocker.com that are reachable without signing in.

### Does it change anything on footlocker.com, or only read data?

It only reads. It looks things up on footlocker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.com/list_deals
