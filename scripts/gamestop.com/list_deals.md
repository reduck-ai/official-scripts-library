# List GameStop deals

Automatically list GameStop deals on gamestop.com. List the products of a deals page of GameStop (gamestop.com), 20 at a time, in the site's order. The default is Deals, the shop's permanent deals page. tabs lists the deals pages it links to now: its offers (for example Buy 1, Get 1 50% off), its categories (Video Games, Collectibles), Reduced Prices and Shop Clearance. tab reads one of them by its id. Each deal has its id and link (Get GameStop product takes the id), title, picture, price in US dollars, the lower price for Pro members apart in pro_price, deal label (SAVE $20, FINAL SALE), rating and review count. GameStop's tiles show no price before the discount: list_price is then null, and regular_price gives the store's own regular price of a product on sale. Deals also holds products whose price is not reduced. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online.

- Site: gamestop.com
- Address: `reduck/gamestop.com/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamestop.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamestop.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Deals, the shop's permanent deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages online now: Deals, then those it links to, in its order.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page. Null on the page of an offer, which shows none.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): The number of products of the deals page, as GameStop states it. Null when the page states none, as past its last page.

## FAQ

### What does "List GameStop deals" do?

List the products of a deals page of GameStop (gamestop.com), 20 at a time, in the site's order. The default is Deals, the shop's permanent deals page. tabs lists the deals pages it links to now: its offers (for example Buy 1, Get 1 50% off), its categories (Video Games, Collectibles), Reduced Prices and Shop Clearance. tab reads one of them by its id. Each deal has its id and link (Get GameStop product takes the id), title, picture, price in US dollars, the lower price for Pro members apart in pro_price, deal label (SAVE $20, FINAL SALE), rating and review count. GameStop's tiles show no price before the discount: list_price is then null, and regular_price gives the store's own regular price of a product on sale. Deals also holds products whose price is not reduced. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online.

### How do I automatically list GameStop deals on gamestop.com?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/list_deals

### Is there a gamestop.com API to list GameStop deals?

You do not need one. "List GameStop deals" drives the real gamestop.com pages in a browser, so it works whether or not gamestop.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to gamestop.com?

No. It only uses pages of gamestop.com that are reachable without signing in.

### Does it change anything on gamestop.com, or only read data?

It only reads. It looks things up on gamestop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamestop.com/list_deals
