# List Razer US store deals

Automatically list Razer US store deals on razer.com. List the products on sale on the Razer US store (razer.com): the deals pages the store links from its menu and banners (for example the holiday campaign), each product with its part number, title, URL, image, sale price and regular price, the saving and the badge the page shows, and its stock status. tabs lists the deals pages found on the store now, whose id can be passed back as tab; without a tab the first one is read. When the store links no deals page, deals is empty.

- Site: razer.com
- Address: `reduck/razer.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/razer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/razer.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs of an earlier call, for example campaigns/razer-holiday. Omit for the first one.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string | null, optional)

## FAQ

### What does "List Razer US store deals" do?

List the products on sale on the Razer US store (razer.com): the deals pages the store links from its menu and banners (for example the holiday campaign), each product with its part number, title, URL, image, sale price and regular price, the saving and the badge the page shows, and its stock status. tabs lists the deals pages found on the store now, whose id can be passed back as tab; without a tab the first one is read. When the store links no deals page, deals is empty.

### How do I automatically list Razer US store deals on razer.com?

Ask an AI agent connected to Reduck to run reduck/razer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/list_deals

### Is there a razer.com API to list Razer US store deals?

You do not need one. "List Razer US store deals" drives the real razer.com pages in a browser, so it works whether or not razer.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to razer.com?

No. It only uses pages of razer.com that are reachable without signing in.

### Does it change anything on razer.com, or only read data?

It only reads. It looks things up on razer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/razer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/razer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/razer.com/list_deals
