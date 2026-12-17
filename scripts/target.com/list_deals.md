# List Target.com deals

Automatically list Target.com deals on target.com. List the products on Target.com's clearance, 24 per page plus the sponsored ones: all of it by default, or one of its pages by an id from tabs, for example Toys Clearance or Under $10. Each deal has its id (tcin), link, title, brand, picture, price and the regular price shown struck through beside it in dollars, rating, review count and whether it is sponsored. price is the first price of the card and price_text the card's words: a product with several variants can show a range ("$7.79 - $12.99"), then price_max is the upper end. price is null when Target only shows the price in the cart. list_price is null when the card shows no regular price, as when only some variants are reduced. Pass next_cursor back as cursor for the next page; it is null on the last one. Returns in tabs the clearance pages that the opened page links to. An id that is not a clearance page is refused. Target's other deals pages (Deals, Electronics Deals) are made of banners and recommendations, not a list of products, so they are not read. Target can refuse a managed browser: the run then fails and says so. Pass a tcin or link to Get Target.com product for its delivery.

- Site: target.com
- Address: `reduck/target.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/target.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/target.com/list_deals
```

## Input

- `tab` (string, optional): A clearance page, by its id from tabs, for example 5tg3d (Toys Clearance). Omit for all the clearance.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the clearance page read.
- `url` (string, required): The page read.
- `tabs` (array, required): The clearance pages that the opened page links to. The page of all the clearance links to the most.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next products. Null on the last page.
- `total_results` (integer, required): Number of products Target counts on this clearance page.

## FAQ

### What does "List Target.com deals" do?

List the products on Target.com's clearance, 24 per page plus the sponsored ones: all of it by default, or one of its pages by an id from tabs, for example Toys Clearance or Under $10. Each deal has its id (tcin), link, title, brand, picture, price and the regular price shown struck through beside it in dollars, rating, review count and whether it is sponsored. price is the first price of the card and price_text the card's words: a product with several variants can show a range ("$7.79 - $12.99"), then price_max is the upper end. price is null when Target only shows the price in the cart. list_price is null when the card shows no regular price, as when only some variants are reduced. Pass next_cursor back as cursor for the next page; it is null on the last one. Returns in tabs the clearance pages that the opened page links to. An id that is not a clearance page is refused. Target's other deals pages (Deals, Electronics Deals) are made of banners and recommendations, not a list of products, so they are not read. Target can refuse a managed browser: the run then fails and says so. Pass a tcin or link to Get Target.com product for its delivery.

### How do I automatically list Target.com deals on target.com?

Ask an AI agent connected to Reduck to run reduck/target.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/list_deals

### Is there a target.com API to list Target.com deals?

You do not need one. "List Target.com deals" drives the real target.com pages in a browser, so it works whether or not target.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to target.com?

No. It only uses pages of target.com that are reachable without signing in.

### Does it change anything on target.com, or only read data?

It only reads. It looks things up on target.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/target.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/target.com/list_deals
