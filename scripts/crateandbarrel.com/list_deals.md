# List Crate & Barrel deals

Automatically list Crate & Barrel deals on crateandbarrel.com. List the products of Crate & Barrel's Sale section (crateandbarrel.com, US), 100 a page: id, name, link, sale price, regular price, the site's price label (Sale, Clearance), promo code, the lines the site puts on each (Lowest Price of the Year!), pictures, rating, review count, free shipping, final sale and stock codes. Optional: one tab of the Sale section (Clearance, a seasonal sale) by its id from tabs, and a sort. Returns the tabs of the Sale section with their product counts.

- Site: crateandbarrel.com
- Address: `reduck/crateandbarrel.com/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crateandbarrel.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Sale section, by its id from tabs (for example 15029 for Clearance). Omit for the whole Sale section.
- `page` (integer, optional): Page of products, 100 a page.
- `sort` (string, optional): Order of the products, as the site's sort menu offers it.

## Output

- `tab` (string, required): The id of the tab read: 7 for the whole Sale section.
- `page` (integer, required)
- `tabs` (array, required): The tabs of the Sale section, to pass back as tab.
- `deals` (array, required)
- `currency` (string, required): The currency of every price: USD.
- `tab_name` (string | null, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Crate & Barrel deals" do?

List the products of Crate & Barrel's Sale section (crateandbarrel.com, US), 100 a page: id, name, link, sale price, regular price, the site's price label (Sale, Clearance), promo code, the lines the site puts on each (Lowest Price of the Year!), pictures, rating, review count, free shipping, final sale and stock codes. Optional: one tab of the Sale section (Clearance, a seasonal sale) by its id from tabs, and a sort. Returns the tabs of the Sale section with their product counts.

### How do I automatically list Crate & Barrel deals on crateandbarrel.com?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/list_deals

### Is there a crateandbarrel.com API to list Crate & Barrel deals?

You do not need one. "List Crate & Barrel deals" drives the real crateandbarrel.com pages in a browser, so it works whether or not crateandbarrel.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, tab_name, total_pages, has_next_page, total_results.

### Do I need to be logged in to crateandbarrel.com?

No. It only uses pages of crateandbarrel.com that are reachable without signing in.

### Does it change anything on crateandbarrel.com, or only read data?

It only reads. It looks things up on crateandbarrel.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crateandbarrel.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crateandbarrel.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crateandbarrel.com/list_deals
