# List BAUHAUS Spain deals

Automatically list BAUHAUS Spain deals on bauhaus.es. List the products of a deals page of bauhaus.es, the Spanish DIY and garden store, one page of 36 at a time, in the site's order. The default is Ofertas, the shop's current promotions. tabs lists the deals pages the shop links to now (for example Outlet or free delivery), and tab reads one of them by its id. Each deal has its product number, link (Get BAUHAUS Spain product takes either), name, price and price before in euros, the unit the price is for, picture, rating, review count, badges and online stock line. On Ofertas, some promotions show no earlier price: list_price is null on these; in Outlet, every product shows one. Pass next_cursor back as cursor for the next page; it is null on the last page. Optional sort, price range and filters. An unknown tab is refused with the list of the ones online. Texts are in Spanish.

- Site: bauhaus.es
- Address: `reduck/bauhaus.es/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example category:outlet/c/10002839. Omit for the shop's current promotions.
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
- `page_count` (integer, optional)

## FAQ

### What does "List BAUHAUS Spain deals" do?

List the products of a deals page of bauhaus.es, the Spanish DIY and garden store, one page of 36 at a time, in the site's order. The default is Ofertas, the shop's current promotions. tabs lists the deals pages the shop links to now (for example Outlet or free delivery), and tab reads one of them by its id. Each deal has its product number, link (Get BAUHAUS Spain product takes either), name, price and price before in euros, the unit the price is for, picture, rating, review count, badges and online stock line. On Ofertas, some promotions show no earlier price: list_price is null on these; in Outlet, every product shows one. Pass next_cursor back as cursor for the next page; it is null on the last page. Optional sort, price range and filters. An unknown tab is refused with the list of the ones online. Texts are in Spanish.

### How do I automatically list BAUHAUS Spain deals on bauhaus.es?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/list_deals

### Is there a bauhaus.es API to list BAUHAUS Spain deals?

You do not need one. "List BAUHAUS Spain deals" drives the real bauhaus.es pages in a browser, so it works whether or not bauhaus.es offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, maxPrice, minPrice, refinements, include_filters.

### What does it return?

It returns tab, url, tabs, deals, title, total, page_count, next_cursor, refinements.

### Do I need to be logged in to bauhaus.es?

No. It only uses pages of bauhaus.es that are reachable without signing in.

### Does it change anything on bauhaus.es, or only read data?

It only reads. It looks things up on bauhaus.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.es/list_deals
