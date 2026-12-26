# List etrailer.com deals

Automatically list etrailer.com deals on etrailer.com. List the products of etrailer.com's Deals page (US store), the whole page or one of its categories (Tow Bar, Trailer Hitch, Coolers…) by the id from tabs: each product's name, URL, part number, deal price in USD, retail price and its label when the card shows one, picture, stock line, rating and review count. Returns the deals categories as tabs. A category with no deal today returns an empty list.

- Site: etrailer.com
- Address: `reduck/etrailer.com/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etrailer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etrailer.com/list_deals
```

## Input

- `tab` (string, optional): A deals category, by its id from tabs (for example Tow_Bar). Omit for the whole Deals page.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)

## FAQ

### What does "List etrailer.com deals" do?

List the products of etrailer.com's Deals page (US store), the whole page or one of its categories (Tow Bar, Trailer Hitch, Coolers…) by the id from tabs: each product's name, URL, part number, deal price in USD, retail price and its label when the card shows one, picture, stock line, rating and review count. Returns the deals categories as tabs. A category with no deal today returns an empty list.

### How do I automatically list etrailer.com deals on etrailer.com?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/list_deals

### Is there a etrailer.com API to list etrailer.com deals?

You do not need one. "List etrailer.com deals" drives the real etrailer.com pages in a browser, so it works whether or not etrailer.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to etrailer.com?

No. It only uses pages of etrailer.com that are reachable without signing in.

### Does it change anything on etrailer.com, or only read data?

It only reads. It looks things up on etrailer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etrailer.com/list_deals
