# List Garmin deals

Automatically list Garmin deals on garmin.com. The products on sale in the Garmin US store (garmin.com/en-US), from its Sales and Promotions page, 18 a page in the site's order: for each its link and product id (pass the link to Get Garmin product), name, short description, badge, sale price and struck-through price in US dollars as numbers and as the page writes them, whether the price is a starting price ("and up"), colors and picture; plus the deals pages the site offers (tabs) and whether another page follows. A page after the last gives an empty list.

- Site: garmin.com
- Address: `reduck/garmin.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by the id of one of the `tabs` this script returns. Default: promotions (Sales and Promotions).
- `page` (integer, optional): Page of the deals page, 18 products a page, from 1.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Garmin deals" do?

The products on sale in the Garmin US store (garmin.com/en-US), from its Sales and Promotions page, 18 a page in the site's order: for each its link and product id (pass the link to Get Garmin product), name, short description, badge, sale price and struck-through price in US dollars as numbers and as the page writes them, whether the price is a starting price ("and up"), colors and picture; plus the deals pages the site offers (tabs) and whether another page follows. A page after the last gives an empty list.

### How do I automatically list Garmin deals on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_deals

### Is there a garmin.com API to list Garmin deals?

You do not need one. "List Garmin deals" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, has_next_page.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It only reads. It looks things up on garmin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/list_deals
