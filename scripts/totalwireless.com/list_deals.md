# List Total Wireless deals

Automatically list Total Wireless deals on totalwireless.com. List the phones on Total Wireless's deals pages (totalwireless.com): each phone's title, part number, URL, image, deal price and the regular price shown beside it (as written and as numbers in USD), the plan condition of the deal as written, and whether it is in stock. Without tab, reads the main Deals page; pass a tab id from tabs (all-deals, in-store-deals, ...) to read that deals page. Returns the deals pages of the site's Deals menu in tabs. A promotion page with no phone, such as the in-store deals page, returns deals empty. A deal shown as free has price null and price_text as written.

- Site: totalwireless.com
- Address: `reduck/totalwireless.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/totalwireless.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs of an earlier call. Omit for the main Deals page (all-deals).

## Output

- `url` (string, required): The URL of the page read.
- `tabs` (array, required): The deals pages of the site's Deals menu.
- `deals` (array, required): The phones the page shows, in its order.
- `tab` (string | null, optional): The tab read, or null for the main Deals page.
- `heading` (string | null, optional): The main heading of the page, as written.

## FAQ

### What does "List Total Wireless deals" do?

List the phones on Total Wireless's deals pages (totalwireless.com): each phone's title, part number, URL, image, deal price and the regular price shown beside it (as written and as numbers in USD), the plan condition of the deal as written, and whether it is in stock. Without tab, reads the main Deals page; pass a tab id from tabs (all-deals, in-store-deals, ...) to read that deals page. Returns the deals pages of the site's Deals menu in tabs. A promotion page with no phone, such as the in-store deals page, returns deals empty. A deal shown as free has price null and price_text as written.

### How do I automatically list Total Wireless deals on totalwireless.com?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_deals

### Is there a totalwireless.com API to list Total Wireless deals?

You do not need one. "List Total Wireless deals" drives the real totalwireless.com pages in a browser, so it works whether or not totalwireless.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, heading.

### Do I need to be logged in to totalwireless.com?

No. It only uses pages of totalwireless.com that are reachable without signing in.

### Does it change anything on totalwireless.com, or only read data?

It only reads. It looks things up on totalwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/totalwireless.com/list_deals
