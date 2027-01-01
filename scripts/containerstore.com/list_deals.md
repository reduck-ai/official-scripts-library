# List Container Store clearance deals

Automatically list Container Store clearance deals on containerstore.com. List the products of The Container Store's (containerstore.com, US) Clearance page, 60 a page: id, name, link, sale price and the regular price it strikes through, in USD, price texts, rating, review count, colors, badge and picture of each, plus the total count and the number of pages. Returns the clearance sections the page lists (Storage, Closet, Kitchen…) in tabs; pass a tab's id as tab to read that section only. An empty section gives an empty list.

- Site: containerstore.com
- Address: `reduck/containerstore.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/containerstore.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/containerstore.com/list_deals
```

## Input

- `tab` (string, optional): A clearance section, by its id from tabs (for example clearance-storage). Omit for the whole Clearance page.
- `page` (integer, optional): Results page, 60 products a page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The clearance sections the Clearance page lists. Empty when a section is read.
- `deals` (array, required)
- `total` (integer | null, required): Number of products in this place, on all pages.
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `last_page` (integer | null, optional)

## FAQ

### What does "List Container Store clearance deals" do?

List the products of The Container Store's (containerstore.com, US) Clearance page, 60 a page: id, name, link, sale price and the regular price it strikes through, in USD, price texts, rating, review count, colors, badge and picture of each, plus the total count and the number of pages. Returns the clearance sections the page lists (Storage, Closet, Kitchen…) in tabs; pass a tab's id as tab to read that section only. An empty section gives an empty list.

### How do I automatically list Container Store clearance deals on containerstore.com?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/list_deals

### Is there a containerstore.com API to list Container Store clearance deals?

You do not need one. "List Container Store clearance deals" drives the real containerstore.com pages in a browser, so it works whether or not containerstore.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, last_page.

### Do I need to be logged in to containerstore.com?

No. It only uses pages of containerstore.com that are reachable without signing in.

### Does it change anything on containerstore.com, or only read data?

It only reads. It looks things up on containerstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/containerstore.com/list_deals
