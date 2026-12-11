# List Foot Locker France deals

Automatically list Foot Locker France deals on footlocker.fr. Lists the products of the promotions (Promos) of Foot Locker France (www.footlocker.fr), one page of up to 48 at a time: for each product its id, name, link, picture, colour, price and price before the discount in EUR, the lowest price of the last 30 days that the site gives, rating, review count and badges. Without tab it reads all the promotions (sale); tabs lists the promotion pages of the site menu (men, women, kids, shoes, clothing, brands): pass an id from tabs as tab to read that page only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page.

- Site: footlocker.fr
- Address: `reduck/footlocker.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/footlocker.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion page, from tabs of an earlier call, for example sale/homme/chaussures or sale/nike. sale is all the promotions.
- `cursor` (string, optional): next_cursor of an earlier call with the same tab, for the next page. Leave it out for the first page.

## Output

- `tab` (string, required): The id of the page read.
- `page` (integer, required): The number of the page read, from 0.
- `tabs` (array, required): The promotion pages of the site menu.
- `deals` (array, required)
- `total` (integer, required): How many products the page lists, all pages together.
- `page_count` (integer, required)
- `next_cursor` (string | null, required): Pass it as cursor, with the same tab, for the next page. Null on the last page.

## FAQ

### What does "List Foot Locker France deals" do?

Lists the products of the promotions (Promos) of Foot Locker France (www.footlocker.fr), one page of up to 48 at a time: for each product its id, name, link, picture, colour, price and price before the discount in EUR, the lowest price of the last 30 days that the site gives, rating, review count and badges. Without tab it reads all the promotions (sale); tabs lists the promotion pages of the site menu (men, women, kids, shoes, clothing, brands): pass an id from tabs as tab to read that page only. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page.

### How do I automatically list Foot Locker France deals on footlocker.fr?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/list_deals

### Is there a footlocker.fr API to list Foot Locker France deals?

You do not need one. "List Foot Locker France deals" drives the real footlocker.fr pages in a browser, so it works whether or not footlocker.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, page, tabs, deals, total, page_count, next_cursor.

### Do I need to be logged in to footlocker.fr?

No. It only uses pages of footlocker.fr that are reachable without signing in.

### Does it change anything on footlocker.fr, or only read data?

It only reads. It looks things up on footlocker.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/footlocker.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/footlocker.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/footlocker.fr/list_deals
