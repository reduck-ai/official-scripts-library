# List Mercari US deals

Automatically list Mercari US deals on mercari.com. List the items on the deals page of Mercari US (mercari.com): its sections (for example Women's handbags, Toys & Collectibles) and the items each one shows, with title, URL, photo, price in US dollars, the earlier price when the seller lowered it, the deal label as Mercari writes it (for example 30% OFF, a coupon taken off at checkout), brand, condition, category and status. Pass a section id from tabs as tab to read one section only. A section can be empty for a time; it then has an item_count of 0 and adds no deal.

- Site: mercari.com
- Address: `reduck/mercari.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercari.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs (for example fp_daily_deals_spring_2023_3_6item). Omit to get the items of every section.

## Output

- `url` (string, required): The deals page read.
- `tabs` (array, required): The item sections of the deals page.
- `deals` (array, required): The items of the sections read, in page order. Empty when the sections show no item now.
- `tab` (string | null, optional): The section asked for, or null for every section.

## FAQ

### What does "List Mercari US deals" do?

List the items on the deals page of Mercari US (mercari.com): its sections (for example Women's handbags, Toys & Collectibles) and the items each one shows, with title, URL, photo, price in US dollars, the earlier price when the seller lowered it, the deal label as Mercari writes it (for example 30% OFF, a coupon taken off at checkout), brand, condition, category and status. Pass a section id from tabs as tab to read one section only. A section can be empty for a time; it then has an item_count of 0 and adds no deal.

### How do I automatically list Mercari US deals on mercari.com?

Ask an AI agent connected to Reduck to run reduck/mercari.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_deals

### Is there a mercari.com API to list Mercari US deals?

You do not need one. "List Mercari US deals" drives the real mercari.com pages in a browser, so it works whether or not mercari.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to mercari.com?

No. It only uses pages of mercari.com that are reachable without signing in.

### Does it change anything on mercari.com, or only read data?

It only reads. It looks things up on mercari.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercari.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercari.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercari.com/list_deals
