# List Daily Steals deals

Automatically list Daily Steals deals on dailysteals.com. List the deals of Daily Steals (dailysteals.com), a US deals shop: Today's Steals by default, or another of its deals pages (Weekly Steals, Yesterday's Steals, its featured collections such as Black Friday Savings or Recently Reduced) by the id from tabs. 15 deals a page: each one's id, title, URL, image, sale price (a range when its options differ in price), MSRP, discount in percent and the badge of its card. Optional: a sort and filters (price range, brand, condition, category) taken from refinements. Returns the deals pages of the shop in tabs and the filters available for this view. Pass next_cursor back as cursor for the next page; it is null on the last page. A page whose deals are sold out returns deals empty.

- Site: dailysteals.com
- Address: `reduck/dailysteals.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dailysteals.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the shop, by its id from tabs (for example home-page-weeks-deals or featured-collections/black-friday-steals). Default: Today's Steals.
- `sort` (string, optional): Sort order the site offers. Omit for the page's default (featured).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first. A page holds 15 deals, or 36 on the collections the server renders.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call: price:20-50, brands:<name>, conditions:New, categories:<path>. Values of one group are combined as the page does. One price range at most.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page; null on the last page.
- `refinements` (array, required)
- `total_results` (integer | null, optional): Number of deals on this page with these filters, as the site counts them.

## FAQ

### What does "List Daily Steals deals" do?

List the deals of Daily Steals (dailysteals.com), a US deals shop: Today's Steals by default, or another of its deals pages (Weekly Steals, Yesterday's Steals, its featured collections such as Black Friday Savings or Recently Reduced) by the id from tabs. 15 deals a page: each one's id, title, URL, image, sale price (a range when its options differ in price), MSRP, discount in percent and the badge of its card. Optional: a sort and filters (price range, brand, condition, category) taken from refinements. Returns the deals pages of the shop in tabs and the filters available for this view. Pass next_cursor back as cursor for the next page; it is null on the last page. A page whose deals are sold out returns deals empty.

### How do I automatically list Daily Steals deals on dailysteals.com?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_deals

### Is there a dailysteals.com API to list Daily Steals deals?

You do not need one. "List Daily Steals deals" drives the real dailysteals.com pages in a browser, so it works whether or not dailysteals.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to dailysteals.com?

No. It only uses pages of dailysteals.com that are reachable without signing in.

### Does it change anything on dailysteals.com, or only read data?

It only reads. It looks things up on dailysteals.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dailysteals.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dailysteals.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dailysteals.com/list_deals
