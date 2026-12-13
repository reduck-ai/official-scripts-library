# List Provantage deals

Automatically list Provantage deals on provantage.com. List the products on a Provantage deals list (its SAVE! menu: Instant Savings, Open Box Specials, Mail-in Rebates), one page at a time: each product's SKU, title, URL, image, brand, manufacturer part number, category, current price, struck-through price before the discount, the Save % badge, the offer label (for example Includes $15.00 Instant Savings) and stock. Without tab it reads Instant Savings. Returns the tabs with their ids and whether a next page exists.

- Site: provantage.com
- Address: `reduck/provantage.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_deals
```

## Input

- `tab` (string, optional): Which deals list of the SAVE! menu to read, by its id from tabs.
- `page` (integer, optional): Page of the list, 1 for the first.

## Output

- `tab` (string, required): Id of the list read.
- `url` (string, required): The list page read.
- `page` (integer, required): Page number read.
- `tabs` (array, required): The deals lists of the shop.
- `deals` (array, required): The products of the page, in page order.
- `has_next_page` (boolean, required): True when the pager links to a page after this one.

## FAQ

### What does "List Provantage deals" do?

List the products on a Provantage deals list (its SAVE! menu: Instant Savings, Open Box Specials, Mail-in Rebates), one page at a time: each product's SKU, title, URL, image, brand, manufacturer part number, category, current price, struck-through price before the discount, the Save % badge, the offer label (for example Includes $15.00 Instant Savings) and stock. Without tab it reads Instant Savings. Returns the tabs with their ids and whether a next page exists.

### How do I automatically list Provantage deals on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_deals

### Is there a provantage.com API to list Provantage deals?

You do not need one. "List Provantage deals" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It only reads. It looks things up on provantage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/list_deals
