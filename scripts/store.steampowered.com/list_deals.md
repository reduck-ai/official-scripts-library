# List Steam store deals

Automatically list Steam store deals on store.steampowered.com. List the items the Steam store sells below their regular price now (its Specials listing), 50 a page: each deal's url, app id, name, price and price before the discount (numbers and as shown), discount label and percent, capsule picture, release date, platforms, review summary with the percent of positive reviews as rating out of 100 and the review count. Optional: a tab by its id from tabs (all, games, dlc, software, soundtracks, bundles), the store's sort, a maximum price, tags, hide free-to-play and operating systems. Returns tabs, total_results and has_next_page; pass page + 1 for the next page. Prices are in the currency the store shows for the browser's country. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: store.steampowered.com
- Address: `reduck/store.steampowered.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.steampowered.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/list_deals
```

## Input

- `os` (array, optional): Operating systems the item must run on.
- `tab` (string, optional): A tab by its id from tabs: all, games, dlc, software, soundtracks, bundles.
- `page` (integer, optional): Page of 50 deals. has_next_page says when to stop.
- `sort` (string, optional): Sort order: _ASC (relevance, the default), Released_DESC, Name_ASC, Price_ASC, Price_DESC, Reviews_DESC.
- `tags` (array, optional): Steam tag ids, all of which must apply (for example 492 Indie, 19 Action).
- `max_price` (number, optional): Maximum price, in the store's currency, as the price slider offers it (5, 10, 15 … 60).
- `hide_free_to_play` (boolean, optional): Hide free-to-play items.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Steam store deals" do?

List the items the Steam store sells below their regular price now (its Specials listing), 50 a page: each deal's url, app id, name, price and price before the discount (numbers and as shown), discount label and percent, capsule picture, release date, platforms, review summary with the percent of positive reviews as rating out of 100 and the review count. Optional: a tab by its id from tabs (all, games, dlc, software, soundtracks, bundles), the store's sort, a maximum price, tags, hide free-to-play and operating systems. Returns tabs, total_results and has_next_page; pass page + 1 for the next page. Prices are in the currency the store shows for the browser's country. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Steam store deals on store.steampowered.com?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/list_deals

### Is there a store.steampowered.com API to list Steam store deals?

You do not need one. "List Steam store deals" drives the real store.steampowered.com pages in a browser, so it works whether or not store.steampowered.com offers an API for this.

### What information do I need to provide?

Optional: os, tab, page, sort, tags, max_price, hide_free_to_play.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to store.steampowered.com?

No. It only uses pages of store.steampowered.com that are reachable without signing in.

### Does it change anything on store.steampowered.com, or only read data?

It only reads. It looks things up on store.steampowered.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.steampowered.com/list_deals
