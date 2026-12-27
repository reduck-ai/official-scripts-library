# List AgriEuro Italy deals

Automatically list AgriEuro Italy deals on agrieuro.com. List the reduced products of the outlet of AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, 20 at a time, in the site's order: popularity, or by price or discount with sort. Each deal has its id and link (Get AgriEuro Italy product takes either), name, brand, price and the price outside the outlet in euros, discount, picture, stock line, free delivery with its estimated dates, rating, review count, EAN and the condition its name states (small cosmetic defects, used for a test, no original packaging…). tabs gives the whole outlet and, when the whole outlet is read, each of its categories, such as chainsaws or pizza ovens: pass an id back as tab to read that one only. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the end returns an empty list. A few outlet products show no price before a discount: their list_price is null. An unknown tab fails with cause "not_found". The shop has no choice of delivery place, so ships_to is null. Texts are in Italian.

- Site: agrieuro.com
- Address: `reduck/agrieuro.com/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agrieuro.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/list_deals
```

## Input

- `tab` (string, optional): A part of the outlet, by its id from tabs. Default: the whole outlet.
- `sort` (string, optional): The site's sort control: score-desc (popularity, its default), price-asc, price-desc, or discount-desc (largest discount first).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List AgriEuro Italy deals" do?

List the reduced products of the outlet of AgriEuro Italy (agrieuro.com), the garden, farm and workshop machinery shop, 20 at a time, in the site's order: popularity, or by price or discount with sort. Each deal has its id and link (Get AgriEuro Italy product takes either), name, brand, price and the price outside the outlet in euros, discount, picture, stock line, free delivery with its estimated dates, rating, review count, EAN and the condition its name states (small cosmetic defects, used for a test, no original packaging…). tabs gives the whole outlet and, when the whole outlet is read, each of its categories, such as chainsaws or pizza ovens: pass an id back as tab to read that one only. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the end returns an empty list. A few outlet products show no price before a discount: their list_price is null. An unknown tab fails with cause "not_found". The shop has no choice of delivery place, so ships_to is null. Texts are in Italian.

### How do I automatically list AgriEuro Italy deals on agrieuro.com?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/list_deals

### Is there a agrieuro.com API to list AgriEuro Italy deals?

You do not need one. "List AgriEuro Italy deals" drives the real agrieuro.com pages in a browser, so it works whether or not agrieuro.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to agrieuro.com?

No. It only uses pages of agrieuro.com that are reachable without signing in.

### Does it change anything on agrieuro.com, or only read data?

It only reads. It looks things up on agrieuro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agrieuro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agrieuro.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agrieuro.com/list_deals
