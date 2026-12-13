# List MUJI Europe deals

Automatically list MUJI Europe deals on muji.eu. List the products of an offers page of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market), in the site's order, 40 at a time. The default is the shop's offers page, which the shop can send to one of its sections, such as the clearance: tab in the answer says which page was read. tabs lists the offers pages of the shop's menu (seasonal offers, multi-buy offers, clearance, and their departments), and tab reads one of them by its id. Each deal has its link (Get MUJI Europe product takes it), SKU, title, picture, price and struck-through price before the discount, the badges of the card (for example Last Chance) and its colours. MUJI also puts products with no struck-through price on these pages: their list_price is null. A multi-buy discount is in the badges and never taken off the price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in the language of the shop.

- Site: muji.eu
- Address: `reduck/muji.eu/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/muji.eu/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs, for example sale/seasonal-offers. Omit for the shop's offers page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `market` (string, optional): The MUJI Europe shop: france (EUR), germany (EUR) or uk (GBP). Each shop has its own offers and prices.

## Output

- `tab` (string, required): The id of the offers page read.
- `url` (string, required): The offers page read.
- `tabs` (array, required): The offers pages of the shop's menu, in its order.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the offers page, as MUJI writes it.
- `market` (string, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the offers page, as MUJI states it.

## FAQ

### What does "List MUJI Europe deals" do?

List the products of an offers page of a MUJI Europe shop (France, Germany or United Kingdom, chosen with market), in the site's order, 40 at a time. The default is the shop's offers page, which the shop can send to one of its sections, such as the clearance: tab in the answer says which page was read. tabs lists the offers pages of the shop's menu (seasonal offers, multi-buy offers, clearance, and their departments), and tab reads one of them by its id. Each deal has its link (Get MUJI Europe product takes it), SKU, title, picture, price and struck-through price before the discount, the badges of the card (for example Last Chance) and its colours. MUJI also puts products with no struck-through price on these pages: their list_price is null. A multi-buy discount is in the badges and never taken off the price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in the language of the shop.

### How do I automatically list MUJI Europe deals on muji.eu?

Ask an AI agent connected to Reduck to run reduck/muji.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_deals

### Is there a muji.eu API to list MUJI Europe deals?

You do not need one. "List MUJI Europe deals" drives the real muji.eu pages in a browser, so it works whether or not muji.eu offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, market.

### What does it return?

It returns tab, url, tabs, deals, title, market, next_cursor, total_results.

### Do I need to be logged in to muji.eu?

No. It only uses pages of muji.eu that are reachable without signing in.

### Does it change anything on muji.eu, or only read data?

It only reads. It looks things up on muji.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/muji.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/muji.eu/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/muji.eu/list_deals
