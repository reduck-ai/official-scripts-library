# List Delhaize Belgium deals

Automatically list Delhaize Belgium deals on delhaize.be. List the products in promotion at the Belgian supermarket Delhaize (delhaize.be), in Dutch or French: without tab, every product of the site's promotions page, 20 a page, with its sort orders and its categories; pass page for the next one while has_next_page is true. tabs lists the site's other deals pages (online stock deals, products with free delivery, fast deals), each with an id: pass it as tab to read that page. Each deal has its id and link (Get Delhaize Belgium product takes both), name, brand, size, price in euros, the struck-through price when the price itself is reduced, and its promotions as the site writes them ("1+1 gratis", "3 voor €5", "-25%") with their dates and whether they need the free SuperPlus card or an online order: price is then the regular one and list_price is null. zipCode sets the Belgian delivery postcode, for the stock of the store that delivers there. An out-of-stock product has no price, as on the site. A page past the last one returns an empty list. A deals page that is no longer online fails with cause "not_found".

- Site: delhaize.be
- Address: `reduck/delhaize.be/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delhaize.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delhaize.be/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for every product in promotion.
- `page` (integer, optional): Page of results.
- `sort` (string, optional): Order of the promotions: by category as the site shows them, relevance, popularity, lowest price per item, or best Nutri-Score. Not with tab.
- `zipCode` (string, optional): A Belgian postcode, e.g. 1000: stock and delivery are then those of the store that delivers there.
- `category` (string, optional): Keep one category, by its id from categories. Not with tab.
- `language` (string, optional): Language of the site: Dutch or French. Each has its own tab ids.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)
- `ships_to` (string | null, optional)
- `categories` (array, optional)

## FAQ

### What does "List Delhaize Belgium deals" do?

List the products in promotion at the Belgian supermarket Delhaize (delhaize.be), in Dutch or French: without tab, every product of the site's promotions page, 20 a page, with its sort orders and its categories; pass page for the next one while has_next_page is true. tabs lists the site's other deals pages (online stock deals, products with free delivery, fast deals), each with an id: pass it as tab to read that page. Each deal has its id and link (Get Delhaize Belgium product takes both), name, brand, size, price in euros, the struck-through price when the price itself is reduced, and its promotions as the site writes them ("1+1 gratis", "3 voor €5", "-25%") with their dates and whether they need the free SuperPlus card or an online order: price is then the regular one and list_price is null. zipCode sets the Belgian delivery postcode, for the stock of the store that delivers there. An out-of-stock product has no price, as on the site. A page past the last one returns an empty list. A deals page that is no longer online fails with cause "not_found".

### How do I automatically list Delhaize Belgium deals on delhaize.be?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/list_deals

### Is there a delhaize.be API to list Delhaize Belgium deals?

You do not need one. "List Delhaize Belgium deals" drives the real delhaize.be pages in a browser, so it works whether or not delhaize.be offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, zipCode, category, language.

### What does it return?

It returns tab, url, page, tabs, deals, ships_to, categories, total_count, has_next_page.

### Do I need to be logged in to delhaize.be?

No. It only uses pages of delhaize.be that are reachable without signing in.

### Does it change anything on delhaize.be, or only read data?

It only reads. It looks things up on delhaize.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delhaize.be/list_deals
