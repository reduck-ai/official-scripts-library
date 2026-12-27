# List Carrefour Italy deals

Automatically list Carrefour Italy deals on carrefour.it. List the products of Carrefour.it's (Italy) Promozioni page, 25 at a time, in the site's order or another of its sorts. tabs lists the promotion pages of the site's menu (all promotions, fresh products on offer, discounts for pickup in store); pass an id back as tab to read that page only. Each deal has its product id and link (Get Carrefour Italy product takes either), name, brand, price in euros and the struck-through price before the discount, discount, unit price, the promotion label (OFFERTA, or PAYBACK for the loyalty programme) with its end date, and picture. Some products of these pages show no struck-through price, more of them near the end of a list: their list_price is null, and cut_price says when the card shows the lowered-price symbol instead. Sponsored products are not returned. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the end returns an empty list. An unknown tab is refused with the list of the ones online. Prices are those the online shop shows to a visitor who set no delivery address. Texts are in Italian.

- Site: carrefour.it
- Address: `reduck/carrefour.it/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.it/list_deals
```

## Input

- `tab` (string, optional): A promotion page, by its id from tabs, e.g. offerte-prodotti-freschi. Omit for all promotions.
- `sort` (string, optional): The site's sort: best sellers, promotion, price up, price down, name. Omit for the page's own order.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required): Null past the last product, where the page gives no count.

## FAQ

### What does "List Carrefour Italy deals" do?

List the products of Carrefour.it's (Italy) Promozioni page, 25 at a time, in the site's order or another of its sorts. tabs lists the promotion pages of the site's menu (all promotions, fresh products on offer, discounts for pickup in store); pass an id back as tab to read that page only. Each deal has its product id and link (Get Carrefour Italy product takes either), name, brand, price in euros and the struck-through price before the discount, discount, unit price, the promotion label (OFFERTA, or PAYBACK for the loyalty programme) with its end date, and picture. Some products of these pages show no struck-through price, more of them near the end of a list: their list_price is null, and cut_price says when the card shows the lowered-price symbol instead. Sponsored products are not returned. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the end returns an empty list. An unknown tab is refused with the list of the ones online. Prices are those the online shop shows to a visitor who set no delivery address. Texts are in Italian.

### How do I automatically list Carrefour Italy deals on carrefour.it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/list_deals

### Is there a carrefour.it API to list Carrefour Italy deals?

You do not need one. "List Carrefour Italy deals" drives the real carrefour.it pages in a browser, so it works whether or not carrefour.it offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor, total_results.

### Do I need to be logged in to carrefour.it?

No. It only uses pages of carrefour.it that are reachable without signing in.

### Does it change anything on carrefour.it, or only read data?

It only reads. It looks things up on carrefour.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.it/list_deals
