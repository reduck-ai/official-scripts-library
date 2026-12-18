# List Tracfone deals

Automatically list Tracfone deals on tracfone.com. List the phones on Tracfone.com's deals pages: each phone's title, product id, URL, image, price and the price before the discount when the page strikes one through (both as Tracfone writes them and as numbers in USD), the promotion banner of the card (for example "Free moto buds 2 w/1-mo $40 plan or higher") and whether it is in stock. Without tab, reads the main Deals page; pass a tab id from tabs (discounted-favorites, clearance-sale, military-discount, aarp…) to read that page. Returns the deals pages of the site's Deals menu in tabs. A page that is a promotion with no phone grid, or a listing with no product today, returns deals empty. A phone without a struck-through price has list_price null. Service plan cards of the Deals page are not returned.

- Site: tracfone.com
- Address: `reduck/tracfone.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tracfone.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs of an earlier call (for example clearance-sale or discounted-favorites). Omit for the main Deals page (all-deals).

## Output

- `url` (string, required): The URL of the page read.
- `tabs` (array, required): The deals pages of the site's Deals menu.
- `deals` (array, required): The phones the page shows, in its order.
- `tab` (string | null, optional): The tab read, or null for the main Deals page.
- `heading` (string | null, optional): The main heading of the page, as written.

## FAQ

### What does "List Tracfone deals" do?

List the phones on Tracfone.com's deals pages: each phone's title, product id, URL, image, price and the price before the discount when the page strikes one through (both as Tracfone writes them and as numbers in USD), the promotion banner of the card (for example "Free moto buds 2 w/1-mo $40 plan or higher") and whether it is in stock. Without tab, reads the main Deals page; pass a tab id from tabs (discounted-favorites, clearance-sale, military-discount, aarp…) to read that page. Returns the deals pages of the site's Deals menu in tabs. A page that is a promotion with no phone grid, or a listing with no product today, returns deals empty. A phone without a struck-through price has list_price null. Service plan cards of the Deals page are not returned.

### How do I automatically list Tracfone deals on tracfone.com?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_deals

### Is there a tracfone.com API to list Tracfone deals?

You do not need one. "List Tracfone deals" drives the real tracfone.com pages in a browser, so it works whether or not tracfone.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, heading.

### Do I need to be logged in to tracfone.com?

No. It only uses pages of tracfone.com that are reachable without signing in.

### Does it change anything on tracfone.com, or only read data?

It only reads. It looks things up on tracfone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tracfone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tracfone.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tracfone.com/list_deals
