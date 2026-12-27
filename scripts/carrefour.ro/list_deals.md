# List Carrefour Romania deals

Automatically list Carrefour Romania deals on carrefour.ro. List the products that Carrefour.ro (Romania) sells below their regular price. tabs lists the places that have them: the sections of the weekly offers page (Oferte Saptamanale), then each department of the shop's menu, read with the site's sort by discount, biggest first; pass an id back as tab to read that place only. Without tab, the first section of the weekly offers is read, or the first department when no weekly offers are online. Each deal has its product id (Get Carrefour Romania product takes it), product code, link, name, price in lei (RON) and the struck-through price before the discount, discount label, the price for holders of the Act for Good loyalty card, picture, and in a department its rating and review count. Products of these pages with no struck-through price, such as those reduced only for card holders, are left out. validity is the period the weekly offers state. Pass next_cursor back as cursor for the next page, which can hold no deal; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Romanian.

- Site: carrefour.ro
- Address: `reduck/carrefour.ro/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/list_deals
```

## Input

- `tab` (string, optional)
- `limit` (integer, optional)
- `cursor` (integer, optional): next_cursor of the previous page, with the same tab; 0 for the first.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `url` (string, optional)
- `currency` (string, optional)
- `validity` (string | null, optional)

## FAQ

### What does "List Carrefour Romania deals" do?

List the products that Carrefour.ro (Romania) sells below their regular price. tabs lists the places that have them: the sections of the weekly offers page (Oferte Saptamanale), then each department of the shop's menu, read with the site's sort by discount, biggest first; pass an id back as tab to read that place only. Without tab, the first section of the weekly offers is read, or the first department when no weekly offers are online. Each deal has its product id (Get Carrefour Romania product takes it), product code, link, name, price in lei (RON) and the struck-through price before the discount, discount label, the price for holders of the Act for Good loyalty card, picture, and in a department its rating and review count. Products of these pages with no struck-through price, such as those reduced only for card holders, are left out. validity is the period the weekly offers state. Pass next_cursor back as cursor for the next page, which can hold no deal; it is null on the last page. An unknown tab is refused with the list of the ones online. Texts are in Romanian.

### How do I automatically list Carrefour Romania deals on carrefour.ro?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/list_deals

### Is there a carrefour.ro API to list Carrefour Romania deals?

You do not need one. "List Carrefour Romania deals" drives the real carrefour.ro pages in a browser, so it works whether or not carrefour.ro offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, validity, next_cursor.

### Do I need to be logged in to carrefour.ro?

No. It only uses pages of carrefour.ro that are reachable without signing in.

### Does it change anything on carrefour.ro, or only read data?

It only reads. It looks things up on carrefour.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.ro/list_deals
