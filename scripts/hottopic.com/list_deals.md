# List Hot Topic deals

Automatically list Hot Topic deals on hottopic.com. List the products of Hot Topic's (hottopic.com, US) Sale pages, 20 a page: id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels (for example "20% Off", "Buy Two, Get One Free"), rating and image of each, plus the total count and the number of pages. Returns the sale pages of the moment in tabs (clearance by department, limited time sales, offers on a product line); pass the id of one as tab to read that page only, or omit it for the page of all sale items. Tabs change with Hot Topic's promotions. A tab that no longer exists fails with a message that says so, and a page past the last one gives an empty list.

- Site: hottopic.com
- Address: `reduck/hottopic.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hottopic.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hottopic.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale page from tabs (for example shop-all-clearance or shop-all-clearance/guys). Omit for all sale items.
- `page` (integer, optional): Results page, 20 products a page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `pages` (integer | null, required)
- `total` (integer | null, required): Number of products of this sale page, on all pages.
- `currency` (string, required): The currency of each price, as a code: USD.

## FAQ

### What does "List Hot Topic deals" do?

List the products of Hot Topic's (hottopic.com, US) Sale pages, 20 a page: id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels (for example "20% Off", "Buy Two, Get One Free"), rating and image of each, plus the total count and the number of pages. Returns the sale pages of the moment in tabs (clearance by department, limited time sales, offers on a product line); pass the id of one as tab to read that page only, or omit it for the page of all sale items. Tabs change with Hot Topic's promotions. A tab that no longer exists fails with a message that says so, and a page past the last one gives an empty list.

### How do I automatically list Hot Topic deals on hottopic.com?

Ask an AI agent connected to Reduck to run reduck/hottopic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hottopic.com/list_deals

### Is there a hottopic.com API to list Hot Topic deals?

You do not need one. "List Hot Topic deals" drives the real hottopic.com pages in a browser, so it works whether or not hottopic.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, pages, total, currency.

### Do I need to be logged in to hottopic.com?

No. It only uses pages of hottopic.com that are reachable without signing in.

### Does it change anything on hottopic.com, or only read data?

It only reads. It looks things up on hottopic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hottopic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hottopic.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hottopic.com/list_deals
