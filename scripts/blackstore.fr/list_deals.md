# List Blackstore France deals

Automatically list Blackstore France deals on blackstore.fr. List the reduced products of a deals page of Blackstore (blackstore.fr, French fashion and sneakers shop), one page at a time, in the shop's order. Without tab, it reads the sale that the shop's menu puts first now, else Last chance, its clearance page. tabs returns the deals pages the shop links to now, with their ids: pass one back as tab. Each deal has its id and link (Get Blackstore France product takes either), name, brand, price in euros, badges and pictures. A reduction is for everyone (price is reduced and list_price is the struck-through price) or for members of the shop's free loyalty programme only (price is what everyone else pays, member_price the reduced price, and coupon gives the offer in the shop's words). Products that the page shows at their usual price are left out, so a page can give fewer deals than products. Pass next_cursor back as cursor for the next page; it is null on the last one. A deals page between two sales lists no product and returns an empty list. An unknown tab is refused. Cards show no stock, delivery or rating: these are null. Texts are in French.

- Site: blackstore.fr
- Address: `reduck/blackstore.fr/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackstore.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example /last-chance/. Omit for the shop's sale of the moment.
- `sort` (string, optional): Sort order: emerchScore-desc (best sellers), price-asc, price-desc. The shop sorts on the member price of a product that has one. Omit for the page's own order.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): The number of products of the page, as the shop counts them, reduced or not. Null when the page lists none.

## FAQ

### What does "List Blackstore France deals" do?

List the reduced products of a deals page of Blackstore (blackstore.fr, French fashion and sneakers shop), one page at a time, in the shop's order. Without tab, it reads the sale that the shop's menu puts first now, else Last chance, its clearance page. tabs returns the deals pages the shop links to now, with their ids: pass one back as tab. Each deal has its id and link (Get Blackstore France product takes either), name, brand, price in euros, badges and pictures. A reduction is for everyone (price is reduced and list_price is the struck-through price) or for members of the shop's free loyalty programme only (price is what everyone else pays, member_price the reduced price, and coupon gives the offer in the shop's words). Products that the page shows at their usual price are left out, so a page can give fewer deals than products. Pass next_cursor back as cursor for the next page; it is null on the last one. A deals page between two sales lists no product and returns an empty list. An unknown tab is refused. Cards show no stock, delivery or rating: these are null. Texts are in French.

### How do I automatically list Blackstore France deals on blackstore.fr?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/list_deals

### Is there a blackstore.fr API to list Blackstore France deals?

You do not need one. "List Blackstore France deals" drives the real blackstore.fr pages in a browser, so it works whether or not blackstore.fr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to blackstore.fr?

No. It only uses pages of blackstore.fr that are reachable without signing in.

### Does it change anything on blackstore.fr, or only read data?

It only reads. It looks things up on blackstore.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackstore.fr/list_deals
