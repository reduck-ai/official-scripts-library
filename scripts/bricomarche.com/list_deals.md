# List Bricomarché deals

Automatically list Bricomarché deals on bricomarche.com. List the reduced products of Bricomarché France (bricomarche.com), up to 48 at a time, each with its price and its struck-through price in euros, discount, coupon, picture, stock line, delivery and pickup lines, seller, rating and review count. By default, it reads the site's own Promotions filter over the whole shop. tabs lists the sale pages that the site's home page links to now (such as Destockage), each with its id: pass one as tab to read the reduced products of that page only. These pages show the discounts of Bricomarché's own products for a chosen store only: give zipCode, a French postcode, to read them for the first store that the site's store picker lists for it, which ships_to names; without it, such a page often returns an empty list. min_discount keeps the products reduced by at least this percentage. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

- Site: bricomarche.com
- Address: `reduck/bricomarche.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricomarche.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale page from tabs, such as op-destockage. Leave out for the promotions of the whole shop.
- `sort` (string, optional): Lowest price first, highest price first, or best rated first. Leave out for the site's order.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `zipCode` (string, optional): A postcode of France, such as 69400: gives the discounts and the stock of the first store that the site's store picker lists for it.
- `min_discount` (integer, optional): The minimum discount, in percent: the steps of the site's Promotions filter.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): The number of reduced products the site counts in this place.
- `next_cursor` (integer | null, required)
- `ships_to` (string | null, optional): The store chosen for zipCode. Null when none is chosen.

## FAQ

### What does "List Bricomarché deals" do?

List the reduced products of Bricomarché France (bricomarche.com), up to 48 at a time, each with its price and its struck-through price in euros, discount, coupon, picture, stock line, delivery and pickup lines, seller, rating and review count. By default, it reads the site's own Promotions filter over the whole shop. tabs lists the sale pages that the site's home page links to now (such as Destockage), each with its id: pass one as tab to read the reduced products of that page only. These pages show the discounts of Bricomarché's own products for a chosen store only: give zipCode, a French postcode, to read them for the first store that the site's store picker lists for it, which ships_to names; without it, such a page often returns an empty list. min_discount keeps the products reduced by at least this percentage. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

### How do I automatically list Bricomarché deals on bricomarche.com?

Ask an AI agent connected to Reduck to run reduck/bricomarche.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/list_deals

### Is there a bricomarche.com API to list Bricomarché deals?

You do not need one. "List Bricomarché deals" drives the real bricomarche.com pages in a browser, so it works whether or not bricomarche.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, zipCode, min_discount.

### What does it return?

It returns tab, url, tabs, deals, total, ships_to, next_cursor.

### Do I need to be logged in to bricomarche.com?

No. It only uses pages of bricomarche.com that are reachable without signing in.

### Does it change anything on bricomarche.com, or only read data?

It only reads. It looks things up on bricomarche.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricomarche.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricomarche.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricomarche.com/list_deals
