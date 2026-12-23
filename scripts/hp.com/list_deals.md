# List HP weekly deals

Automatically list HP weekly deals on hp.com. The products of the HP US store's Weekly Deals page (hp.com/us-en/shop), one tab at a time: each deal with its name, link, part number, price after the instant savings, list price (MSRP) before them, HP's savings text, stock, delivery estimate, rating, review count and pictures; and the page's tabs (top deals, laptops, desktops, gaming, printers, monitors...), each with its id and name. Pass a tab id from tabs to read that tab; without it, the first tab (Top Deals). Prices are in US dollars, as HP shows them to a guest.

- Site: hp.com
- Address: `reduck/hp.com/list_deals`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hp.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hp.com/list_deals
```

## Input

- `tab` (string, optional): The id of a tab of the deals page, from tabs (for example "laptops" or "printers"). Omit for the first tab, Top Deals.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, optional)
- `result_count` (integer | null, optional): The count of results the tab shows.

## FAQ

### What does "List HP weekly deals" do?

The products of the HP US store's Weekly Deals page (hp.com/us-en/shop), one tab at a time: each deal with its name, link, part number, price after the instant savings, list price (MSRP) before them, HP's savings text, stock, delivery estimate, rating, review count and pictures; and the page's tabs (top deals, laptops, desktops, gaming, printers, monitors...), each with its id and name. Pass a tab id from tabs to read that tab; without it, the first tab (Top Deals). Prices are in US dollars, as HP shows them to a guest.

### How do I automatically list HP weekly deals on hp.com?

Ask an AI agent connected to Reduck to run reduck/hp.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hp.com/list_deals

### Is there a hp.com API to list HP weekly deals?

You do not need one. "List HP weekly deals" drives the real hp.com pages in a browser, so it works whether or not hp.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency, result_count.

### Do I need to be logged in to hp.com?

No. It only uses pages of hp.com that are reachable without signing in.

### Does it change anything on hp.com, or only read data?

It only reads. It looks things up on hp.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hp.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hp.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hp.com/list_deals
