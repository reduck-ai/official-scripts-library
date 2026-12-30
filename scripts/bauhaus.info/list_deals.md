# List BAUHAUS Germany deals

Automatically list BAUHAUS Germany deals on bauhaus.info. List the products of a deals page of bauhaus.info, the German DIY and garden store, one page of 36 at a time, in the site's order. The default is Angebote, the shop's current offers. tabs lists the deals pages the shop links to now (for example Outlet, or a brand's promotion), and tab reads one of them by its id. Each deal has its product number, link (Get BAUHAUS Germany product takes either), name, price and struck-through price in euros with the word before it (Statt or UVP), the unit the price is for, picture, rating, review count, badges and stock lines. Some offers show no earlier price, such as sets, products from the leaflet and many of the Outlet: list_price is null on these. Pass next_cursor back as cursor for the next page; it is null on the last page. Optional sort, price range and filters. An unknown tab is refused with the list of the ones online. Texts are in German.

- Site: bauhaus.info
- Address: `reduck/bauhaus.info/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.info/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example campaign:Outlet. Omit for the shop's current offers.
- `sort` (string, optional): Sort order: relevance (the site's default), price-asc, price-desc or topseller.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `maxPrice` (number, optional): Maximum price in euros.
- `minPrice` (number, optional): Minimum price in euros.
- `refinements` (array, optional): Filters of the site as id:value, for example brand:Bosch, taken from refinements of an earlier call with include_filters.
- `include_filters` (boolean, optional): Also return the filters of the page, in refinements.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required): Empty without include_filters.
- `title` (string | null, optional)
- `total` (integer, optional): The number of products the site counts on this deals page.
- `ships_to` (string | null, optional): The BAUHAUS store the page names, whose stock is in availability_store.
- `page_count` (integer, optional)

## FAQ

### What does "List BAUHAUS Germany deals" do?

List the products of a deals page of bauhaus.info, the German DIY and garden store, one page of 36 at a time, in the site's order. The default is Angebote, the shop's current offers. tabs lists the deals pages the shop links to now (for example Outlet, or a brand's promotion), and tab reads one of them by its id. Each deal has its product number, link (Get BAUHAUS Germany product takes either), name, price and struck-through price in euros with the word before it (Statt or UVP), the unit the price is for, picture, rating, review count, badges and stock lines. Some offers show no earlier price, such as sets, products from the leaflet and many of the Outlet: list_price is null on these. Pass next_cursor back as cursor for the next page; it is null on the last page. Optional sort, price range and filters. An unknown tab is refused with the list of the ones online. Texts are in German.

### How do I automatically list BAUHAUS Germany deals on bauhaus.info?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/list_deals

### Is there a bauhaus.info API to list BAUHAUS Germany deals?

You do not need one. "List BAUHAUS Germany deals" drives the real bauhaus.info pages in a browser, so it works whether or not bauhaus.info offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, refinements, include_filters.

### What does it return?

It returns tab, url, tabs, deals, title, total, ships_to, page_count, next_cursor, refinements.

### Do I need to be logged in to bauhaus.info?

No. It only uses pages of bauhaus.info that are reachable without signing in.

### Does it change anything on bauhaus.info, or only read data?

It only reads. It looks things up on bauhaus.info and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.info/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.info/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.info/list_deals
