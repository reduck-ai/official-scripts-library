# List Harbor Freight deals

Automatically list Harbor Freight deals on harborfreight.com. List the products of a Harbor Freight deals page (the sale of the moment, Clearance, Member-Only Deals), 36 per page, with price, regular price, rating and brand, and the deals pages the site's Deals menu lists, in tabs. Without a tab it reads the first product page of the Deals menu; pass a tab id from tabs (for example merchandising-promotions/clearance) to read that page. A page with no product returns an empty list.

- Site: harborfreight.com
- Address: `reduck/harborfreight.com/list_deals`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harborfreight.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harborfreight.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example merchandising-promotions/clearance. Omit for the first product page of the Deals menu.
- `page` (integer, optional): Results page, 36 products per page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `tab_name` (string | null, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "List Harbor Freight deals" do?

List the products of a Harbor Freight deals page (the sale of the moment, Clearance, Member-Only Deals), 36 per page, with price, regular price, rating and brand, and the deals pages the site's Deals menu lists, in tabs. Without a tab it reads the first product page of the Deals menu; pass a tab id from tabs (for example merchandising-promotions/clearance) to read that page. A page with no product returns an empty list.

### How do I automatically list Harbor Freight deals on harborfreight.com?

Ask an AI agent connected to Reduck to run reduck/harborfreight.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harborfreight.com/list_deals

### Is there a harborfreight.com API to list Harbor Freight deals?

You do not need one. "List Harbor Freight deals" drives the real harborfreight.com pages in a browser, so it works whether or not harborfreight.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, tab_name, total_pages, has_next_page, total_results.

### Do I need to be logged in to harborfreight.com?

No. It only uses pages of harborfreight.com that are reachable without signing in.

### Does it change anything on harborfreight.com, or only read data?

It only reads. It looks things up on harborfreight.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harborfreight.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harborfreight.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harborfreight.com/list_deals
