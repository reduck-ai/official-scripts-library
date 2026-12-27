# List Brico.be deals

Automatically list Brico.be deals on brico.be. List the promotions that brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) shows in one place of its deals menu (for example Winter Deals, last pieces, online-only discounts), 24 at a time. Returns the places of the menu in tabs: pass an id back as tab, or omit it to read the first one. The places change with the season. Each deal has its id, name, link, brand, price and struck-through price in euros, discount badge, picture, rating, review count, stock line and seller. price_label says when the price needs the free customer card ("Avec la carte"). A few promotions show no earlier price: their list_price is null. A place with no promotion today returns an empty list. Stop paging when has_next_page is false; a page past the last one fails with an error that says so.

- Site: brico.be
- Address: `reduck/brico.be/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brico.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brico.be/list_deals
```

## Input

- `tab` (string, optional): A place of the deals menu, by its id from tabs (for example winter-deals). Ids differ between languages. Omit for the first place.
- `page` (integer, optional): Page of the place's products, 24 a page. Stop when has_next_page is false.
- `sort` (string, optional): Sort order: default (popular), price_asc, price_desc, highest_discount_desc (best promotions), newest_desc, reviews_desc (best rated).
- `language` (string, optional): Language of the site: fr (French) or nl (Dutch).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `sort` (string | null, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Brico.be deals" do?

List the promotions that brico.be (the Belgian DIY stores Brico, BricoPlanit and BricoCity) shows in one place of its deals menu (for example Winter Deals, last pieces, online-only discounts), 24 at a time. Returns the places of the menu in tabs: pass an id back as tab, or omit it to read the first one. The places change with the season. Each deal has its id, name, link, brand, price and struck-through price in euros, discount badge, picture, rating, review count, stock line and seller. price_label says when the price needs the free customer card ("Avec la carte"). A few promotions show no earlier price: their list_price is null. A place with no promotion today returns an empty list. Stop paging when has_next_page is false; a page past the last one fails with an error that says so.

### How do I automatically list Brico.be deals on brico.be?

Ask an AI agent connected to Reduck to run reduck/brico.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/list_deals

### Is there a brico.be API to list Brico.be deals?

You do not need one. "List Brico.be deals" drives the real brico.be pages in a browser, so it works whether or not brico.be offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, language.

### What does it return?

It returns tab, url, page, sort, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to brico.be?

No. It only uses pages of brico.be that are reachable without signing in.

### Does it change anything on brico.be, or only read data?

It only reads. It looks things up on brico.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brico.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brico.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brico.be/list_deals
