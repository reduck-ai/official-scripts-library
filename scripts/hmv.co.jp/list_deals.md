# List HMV&BOOKS online deals

Automatically list HMV&BOOKS online deals on hmv.co.jp. List the reduced products of HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods), from the campaigns of its campaign page. Without a tab, reads the first campaign the page lists (for example the bargain sale 特価品ワゴンセール, 10 to 90% off). Returns 50 deals a page, each with its id and URL (Get HMV&BOOKS online product takes both), name, artist, sale price in yen with its label, price before the discount, bundle price, picture, rating, review count, format and release date. The sale price is the member price (会員価格): it needs a free HMV account, and an order without an account pays list_price. In a campaign on several items (2点で, 3点で), multi_buy_price is the price when bought together, and a product with no other reduction has no list_price. tabs lists the campaigns and the categories of the one read: pass an id back as tab. Pass next_cursor back as cursor for the next page; it is null on the last one. When no campaign runs, deals and tabs are empty. Texts are in Japanese. HMV shows its store to browsers in Japan only.

- Site: hmv.co.jp
- Address: `reduck/hmv.co.jp/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.co.jp/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/list_deals
```

## Input

- `tab` (string, optional): A campaign, or a category of a campaign, by its id from tabs. Omit for the first campaign.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List HMV&BOOKS online deals" do?

List the reduced products of HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods), from the campaigns of its campaign page. Without a tab, reads the first campaign the page lists (for example the bargain sale 特価品ワゴンセール, 10 to 90% off). Returns 50 deals a page, each with its id and URL (Get HMV&BOOKS online product takes both), name, artist, sale price in yen with its label, price before the discount, bundle price, picture, rating, review count, format and release date. The sale price is the member price (会員価格): it needs a free HMV account, and an order without an account pays list_price. In a campaign on several items (2点で, 3点で), multi_buy_price is the price when bought together, and a product with no other reduction has no list_price. tabs lists the campaigns and the categories of the one read: pass an id back as tab. Pass next_cursor back as cursor for the next page; it is null on the last one. When no campaign runs, deals and tabs are empty. Texts are in Japanese. HMV shows its store to browsers in Japan only.

### How do I automatically list HMV&BOOKS online deals on hmv.co.jp?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/list_deals

### Is there a hmv.co.jp API to list HMV&BOOKS online deals?

You do not need one. "List HMV&BOOKS online deals" drives the real hmv.co.jp pages in a browser, so it works whether or not hmv.co.jp offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to hmv.co.jp?

No. It only uses pages of hmv.co.jp that are reachable without signing in.

### Does it change anything on hmv.co.jp, or only read data?

It only reads. It looks things up on hmv.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.co.jp/list_deals
