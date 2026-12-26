# List Geizhals.de deals

Automatically list Geizhals.de deals on geizhals.de. List the deals page of the Geizhals.de price comparison (Germany and Austria): the shop offers that are now below the product's earlier price, 30 a page. Each deal gives the product and its id (which Get Geizhals.de offers takes), picture, price and earlier price in euros, the drop in percent, the mark of the deal (Top Deal, Tiefstpreis: the lowest price so far), the shop and the link to its offer, availability, shipping, coupon, rating and review count. Geizhals sells nothing itself: the deal is bought at the shop. Optional: one section of the page by its id from tabs (all deals, lowest prices so far, top deals), a category by its id from categories, a manufacturer, a shop, the smallest drop in percent, the period the drop is measured over and the sort order. Pass next_cursor back as cursor for the next page; it is null on the last one. Filters with no deal, or a page past the last, return an empty list.

- Site: geizhals.de
- Address: `reduck/geizhals.de/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/geizhals.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/geizhals.de/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs: deals (all of them), alltime_best (products that were never cheaper on Geizhals), top_deal (the lowest prices with the biggest saving in their category).
- `sort` (string, optional): Sort order, as the site offers it.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `period` (string, optional): The period the drop is measured over.
- `category` (string | null, optional): Only this category, by an id from categories, such as m=1. Null for all.
- `seller_id` (string | null, optional): Only this shop, by the number Geizhals gives it in its links (h_id), such as 167210 for Mediamarkt.de. Null for all.
- `minDiscount` (integer, optional): Smallest drop of the price, in percent. The site starts at 5.
- `manufacturer_id` (string | null, optional): Only this manufacturer, by an id from the manufacturers of search-offers. Null for all.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sections of the deals page.
- `deals` (array, required)
- `categories` (array, required): The categories that have deals with these filters, main ones and their subcategories. Pass an id as category.
- `next_cursor` (integer | null, required)
- `last_page` (integer | null, optional)

## FAQ

### What does "List Geizhals.de deals" do?

List the deals page of the Geizhals.de price comparison (Germany and Austria): the shop offers that are now below the product's earlier price, 30 a page. Each deal gives the product and its id (which Get Geizhals.de offers takes), picture, price and earlier price in euros, the drop in percent, the mark of the deal (Top Deal, Tiefstpreis: the lowest price so far), the shop and the link to its offer, availability, shipping, coupon, rating and review count. Geizhals sells nothing itself: the deal is bought at the shop. Optional: one section of the page by its id from tabs (all deals, lowest prices so far, top deals), a category by its id from categories, a manufacturer, a shop, the smallest drop in percent, the period the drop is measured over and the sort order. Pass next_cursor back as cursor for the next page; it is null on the last one. Filters with no deal, or a page past the last, return an empty list.

### How do I automatically list Geizhals.de deals on geizhals.de?

Ask an AI agent connected to Reduck to run reduck/geizhals.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/geizhals.de/list_deals

### Is there a geizhals.de API to list Geizhals.de deals?

You do not need one. "List Geizhals.de deals" drives the real geizhals.de pages in a browser, so it works whether or not geizhals.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, period, category, seller_id, minDiscount, manufacturer_id.

### What does it return?

It returns tab, url, tabs, deals, last_page, categories, next_cursor.

### Do I need to be logged in to geizhals.de?

No. It only uses pages of geizhals.de that are reachable without signing in.

### Does it change anything on geizhals.de, or only read data?

It only reads. It looks things up on geizhals.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/geizhals.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/geizhals.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/geizhals.de/list_deals
