# List Arnotts deals

Automatically list Arnotts deals on arnotts.ie. List the reduced products of Arnotts (arnotts.ie), the Dublin department store, from its Sale page or one of its sale sections, up to 48 at a time: each with its number, link, name, brand, price and price before the reduction, currency, picture, badges, rating and stock status. tabs gives the sale sections of the shop's menu (women, men, beauty, home, electrical, toys…): pass the id of one back as tab to read it alone. Takes the shop's sort orders, price band and filters. Pass next_cursor back as cursor for the next products; it is null at the end. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds). Between two sales, when the menu has no sale section, the list is empty. A section the shop does not have now is refused with the ids it has.

- Site: arnotts.ie
- Address: `reduck/arnotts.ie/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arnotts.ie/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/list_deals
```

## Input

- `tab` (string, optional): A sale section, by its id from tabs, for example sale/beauty. Default: the whole Sale page.
- `sort` (string, optional): The shop's sort order. Default: its own ranking.
- `limit` (integer, optional): Products a page. The shop shows 48.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): Where to deliver, as the site's delivery location picker offers it: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds).
- `price_max` (number, optional): Highest price, in the store's currency.
- `price_min` (number, optional): Lowest price, in the store's currency.
- `refinements` (array, optional): The shop's filters, each as the value given in refinements of an earlier result, for example "brand:DYSON". Values of one filter are alternatives; different filters all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sale sections of the shop's menu.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required): The filters the shop offers for this list.
- `ships_to` (string | null, optional): The delivery location the page names: "IE (€)" for Ireland, "NI (£)" for Northern Ireland.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Arnotts deals" do?

List the reduced products of Arnotts (arnotts.ie), the Dublin department store, from its Sale page or one of its sale sections, up to 48 at a time: each with its number, link, name, brand, price and price before the reduction, currency, picture, badges, rating and stock status. tabs gives the sale sections of the shop's menu (women, men, beauty, home, electrical, toys…): pass the id of one back as tab to read it alone. Takes the shop's sort orders, price band and filters. Pass next_cursor back as cursor for the next products; it is null at the end. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds). Between two sales, when the menu has no sale section, the list is empty. A section the shop does not have now is refused with the ids it has.

### How do I automatically list Arnotts deals on arnotts.ie?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/list_deals

### Is there a arnotts.ie API to list Arnotts deals?

You do not need one. "List Arnotts deals" drives the real arnotts.ie pages in a browser, so it works whether or not arnotts.ie offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, country, price_max, price_min, refinements.

### What does it return?

It returns tab, url, tabs, deals, ships_to, next_cursor, refinements, total_results.

### Do I need to be logged in to arnotts.ie?

No. It only uses pages of arnotts.ie that are reachable without signing in.

### Does it change anything on arnotts.ie, or only read data?

It only reads. It looks things up on arnotts.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arnotts.ie/list_deals
