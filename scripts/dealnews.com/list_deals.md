# List dealnews deals

Automatically list dealnews deals on dealnews.com. Lists the deals dealnews (dealnews.com) shows now, one page at a time as the site pages them (20 to 50 deals): all its deals by default (its home page), or the deals of one of its categories (Electronics, Computers…) by the id from tabs. Each deal: id, name, dealnews page, link to the store, store, price line as written ("$26", "Up to 80% off") with the price and the price before it as numbers when it is one product, the coupon the price needs with its codes, shipping line and price, condition, whether it is expired, badges (Popular Deal, New, Ends Today), the verified time, picture and write-up. The price already counts the coupon. Returns the categories in tabs. Pass next_cursor back as cursor for the next page.

- Site: dealnews.com
- Address: `reduck/dealnews.com/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealnews.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealnews.com/list_deals
```

## Input

- `tab` (string, optional): A category of dealnews, by its id from tabs (for example c142/Electronics). Omit for all deals (the home page).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `url` (string, required): The dealnews page read.
- `tabs` (array, required): The categories of dealnews, as its menu lists them.
- `deals` (array, required): The deals of the page, in its order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page; null on the last page.
- `tab` (string | null, optional): The category read, or null for all deals.

## FAQ

### What does "List dealnews deals" do?

Lists the deals dealnews (dealnews.com) shows now, one page at a time as the site pages them (20 to 50 deals): all its deals by default (its home page), or the deals of one of its categories (Electronics, Computers…) by the id from tabs. Each deal: id, name, dealnews page, link to the store, store, price line as written ("$26", "Up to 80% off") with the price and the price before it as numbers when it is one product, the coupon the price needs with its codes, shipping line and price, condition, whether it is expired, badges (Popular Deal, New, Ends Today), the verified time, picture and write-up. The price already counts the coupon. Returns the categories in tabs. Pass next_cursor back as cursor for the next page.

### How do I automatically list dealnews deals on dealnews.com?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/list_deals

### Is there a dealnews.com API to list dealnews deals?

You do not need one. "List dealnews deals" drives the real dealnews.com pages in a browser, so it works whether or not dealnews.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor.

### Do I need to be logged in to dealnews.com?

No. It only uses pages of dealnews.com that are reachable without signing in.

### Does it change anything on dealnews.com, or only read data?

It only reads. It looks things up on dealnews.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealnews.com/list_deals
