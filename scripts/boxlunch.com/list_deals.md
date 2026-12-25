# List BoxLunch deals

Automatically list BoxLunch deals on boxlunch.com. List the products of BoxLunch's (boxlunch.com, US) clearance page, or of another of its sale pages: id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels (for example "70% Off Holiday Deals", "BOGO 50% Off"), rating and image of each, plus the total count and the number of pages. Returns the sale pages of the moment in tabs (clearance by department, limited time sales, offers on a product line); pass the id of one as tab to read that page only. Tabs change with BoxLunch's promotions. Some clearance products show no price before the discount: list_price is then null. The tab "sale" is BoxLunch's whole Sale page, which also holds products at their regular price under a "buy one, get one" offer. A tab that no longer exists fails with a message that says so, and a page past the last one gives an empty list.

- Site: boxlunch.com
- Address: `reduck/boxlunch.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boxlunch.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/list_deals
```

## Input

- `tab` (string, optional): The id of a sale page, from tabs (for example shop-all-clearance/women). Omit for the clearance page.
- `page` (integer, optional): Results page.
- `sort` (string, optional): Sort order. Omit for the page's own (featured).
- `limit` (integer, optional): Products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sale pages of the moment, from BoxLunch's Sale menu.
- `deals` (array, required)
- `pages` (integer, required)
- `total` (integer, required): Number of products of this sale page, on all pages.
- `currency` (string, required)

## FAQ

### What does "List BoxLunch deals" do?

List the products of BoxLunch's (boxlunch.com, US) clearance page, or of another of its sale pages: id, name, link, price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels (for example "70% Off Holiday Deals", "BOGO 50% Off"), rating and image of each, plus the total count and the number of pages. Returns the sale pages of the moment in tabs (clearance by department, limited time sales, offers on a product line); pass the id of one as tab to read that page only. Tabs change with BoxLunch's promotions. Some clearance products show no price before the discount: list_price is then null. The tab "sale" is BoxLunch's whole Sale page, which also holds products at their regular price under a "buy one, get one" offer. A tab that no longer exists fails with a message that says so, and a page past the last one gives an empty list.

### How do I automatically list BoxLunch deals on boxlunch.com?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/list_deals

### Is there a boxlunch.com API to list BoxLunch deals?

You do not need one. "List BoxLunch deals" drives the real boxlunch.com pages in a browser, so it works whether or not boxlunch.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, pages, total, currency.

### Do I need to be logged in to boxlunch.com?

No. It only uses pages of boxlunch.com that are reachable without signing in.

### Does it change anything on boxlunch.com, or only read data?

It only reads. It looks things up on boxlunch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boxlunch.com/list_deals
