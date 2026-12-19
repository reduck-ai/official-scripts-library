# List Books-A-Million deals

Automatically list Books-A-Million deals on booksamillion.com. List the offers of Books-A-Million's deals page (booksamillion.com, Holiday Deals or the current sale): its sections in tabs (for example "30% off LEGO", "Buy 1, Get 1 50% off Puzzles"), each with its id, and the products of one section with their price, struck-through retail price and savings badge when the site shows them, picture, stock line, rating and rating count. Pass a tab id to read that section; without it, the first section. Some sections take the discount at checkout, so their products show no retail price. A section that opens a page with no product list fails with an error that names it. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: booksamillion.com
- Address: `reduck/booksamillion.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/booksamillion.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs. Omit for the first section.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)

## FAQ

### What does "List Books-A-Million deals" do?

List the offers of Books-A-Million's deals page (booksamillion.com, Holiday Deals or the current sale): its sections in tabs (for example "30% off LEGO", "Buy 1, Get 1 50% off Puzzles"), each with its id, and the products of one section with their price, struck-through retail price and savings badge when the site shows them, picture, stock line, rating and rating count. Pass a tab id to read that section; without it, the first section. Some sections take the discount at checkout, so their products show no retail price. A section that opens a page with no product list fails with an error that names it. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Books-A-Million deals on booksamillion.com?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/list_deals

### Is there a booksamillion.com API to list Books-A-Million deals?

You do not need one. "List Books-A-Million deals" drives the real booksamillion.com pages in a browser, so it works whether or not booksamillion.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to booksamillion.com?

No. It only uses pages of booksamillion.com that are reachable without signing in.

### Does it change anything on booksamillion.com, or only read data?

It only reads. It looks things up on booksamillion.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/booksamillion.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/booksamillion.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/booksamillion.com/list_deals
