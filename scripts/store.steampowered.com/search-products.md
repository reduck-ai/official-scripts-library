# Search Steam store products

Automatically search Steam store products on store.steampowered.com. Search the Steam store by free-text query, with the store's own sort and filters: maximum price, specials only, hide free-to-play, tags, types (games, DLC, software…) and operating systems. Returns one page of 50 results: query, page, url, total_results, has_next_page, currency and items, each with its url, app id, name, price and list price (numbers and as shown), discount, capsule picture, release date, platforms, review summary as Steam writes it ("Very Positive") with its percent of positive reviews as rating out of 100 and the review count. A free item has price 0; an item that shows no price (not released yet) has price null. Prices are in the currency the store shows for the browser's country. Steam hides adult-only titles from signed-out searches. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: store.steampowered.com
- Address: `reduck/store.steampowered.com/search-products`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.steampowered.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `os` (array, optional): Operating systems the item must run on.
- `page` (integer, optional): Result page, 50 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: _ASC (relevance, the default), Released_DESC (release date), Name_ASC (name), Price_ASC (lowest price), Price_DESC (highest price), Reviews_DESC (user reviews).
- `tags` (array, optional): Steam tag ids, all of which must apply (for example 492 Indie, 19 Action, 4182 Singleplayer).
- `types` (array, optional): Item types, by Steam's id: 998 Games, 21 Downloadable Content, 994 Software, 990 Soundtracks, 992 Videos, 993 Hardware, 996 Bundles, 10 Demos.
- `specials` (boolean, optional): Keep only discounted items (Discounts & Events).
- `max_price` (number, optional): Maximum price, in the store's currency, as the price slider offers it (5, 10, 15 … 60); 0 keeps only free items.
- `hide_free_to_play` (boolean, optional): Hide free-to-play items.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price of the page, read from the symbol the store shows. Null when no item shows a price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Steam store products" do?

Search the Steam store by free-text query, with the store's own sort and filters: maximum price, specials only, hide free-to-play, tags, types (games, DLC, software…) and operating systems. Returns one page of 50 results: query, page, url, total_results, has_next_page, currency and items, each with its url, app id, name, price and list price (numbers and as shown), discount, capsule picture, release date, platforms, review summary as Steam writes it ("Very Positive") with its percent of positive reviews as rating out of 100 and the review count. A free item has price 0; an item that shows no price (not released yet) has price null. Prices are in the currency the store shows for the browser's country. Steam hides adult-only titles from signed-out searches. When Steam refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Steam store products on store.steampowered.com?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/search-products

### Is there a store.steampowered.com API to search Steam store products?

You do not need one. "Search Steam store products" drives the real store.steampowered.com pages in a browser, so it works whether or not store.steampowered.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: os, page, sort, tags, types, specials, max_price, hide_free_to_play.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to store.steampowered.com?

No. It only uses pages of store.steampowered.com that are reachable without signing in.

### Does it change anything on store.steampowered.com, or only read data?

It only reads. It looks things up on store.steampowered.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.steampowered.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.steampowered.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.steampowered.com/search-products
