# List Aroma-Zone deals

Automatically list Aroma-Zone deals on aroma-zone.com. List the products on a deals page of the French natural beauty shop Aroma-Zone (aroma-zone.com), one page of about 36 at a time: by default its Promotions page, which holds the products sold at a reduced price (short dates, revised packaging). tabs lists the deals pages, with the id to pass back as tab; the page of a current promo code offer is one of them, and its products have no struck-through price. Each deal has its name, link and product_id (Get Aroma-Zone product takes both), price, struck-through list_price, discount, unit price, size shown, picture, rating, review count, stock and badges. coupon gives the promo code offer that the page shows, never taken off the price. country sets the delivery country: prices and stock depend on it. A card shows no delivery line. deals is empty past the last page and when the page holds no product today. An unknown tab is refused. Texts are in French.

- Site: aroma-zone.com
- Address: `reduck/aroma-zone.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aroma-zone.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. The default is the shop's Promotions page.
- `page` (integer, optional): Page of the list, about 36 products each. has_next_page says when to stop.
- `sort` (string, optional): The shop's sort orders. Omit for its default, relevance.
- `country` (string, optional): The delivery country, as a two-letter code of the shop's country picker (FR, BE, CH, GB). Prices and stock depend on it; GB prices are in pounds.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the shop.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `country` (string, optional)
- `total_pages` (integer, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Aroma-Zone deals" do?

List the products on a deals page of the French natural beauty shop Aroma-Zone (aroma-zone.com), one page of about 36 at a time: by default its Promotions page, which holds the products sold at a reduced price (short dates, revised packaging). tabs lists the deals pages, with the id to pass back as tab; the page of a current promo code offer is one of them, and its products have no struck-through price. Each deal has its name, link and product_id (Get Aroma-Zone product takes both), price, struck-through list_price, discount, unit price, size shown, picture, rating, review count, stock and badges. coupon gives the promo code offer that the page shows, never taken off the price. country sets the delivery country: prices and stock depend on it. A card shows no delivery line. deals is empty past the last page and when the page holds no product today. An unknown tab is refused. Texts are in French.

### How do I automatically list Aroma-Zone deals on aroma-zone.com?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/list_deals

### Is there a aroma-zone.com API to list Aroma-Zone deals?

You do not need one. "List Aroma-Zone deals" drives the real aroma-zone.com pages in a browser, so it works whether or not aroma-zone.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, country.

### What does it return?

It returns tab, url, page, tabs, deals, country, total_pages, has_next_page, total_results.

### Do I need to be logged in to aroma-zone.com?

No. It only uses pages of aroma-zone.com that are reachable without signing in.

### Does it change anything on aroma-zone.com, or only read data?

It only reads. It looks things up on aroma-zone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aroma-zone.com/list_deals
