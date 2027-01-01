# List Aelfric Eden deals

Automatically list Aelfric Eden deals on aelfriceden.com. List the products on sale at the Aelfric Eden store (aelfriceden.com), from the sale page of its menu, one page at a time (up to 12 products each), with price, struck-through price and discount label. Also returns the sale pages found in the menu as tabs: pass a tab id back to read that page. The list is empty when the sale page has no product.

- Site: aelfriceden.com
- Address: `reduck/aelfriceden.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aelfriceden.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/list_deals
```

## Input

- `tab` (string, optional): An id from tabs. Default: the first sale page of the menu.
- `page` (integer, optional)
- `sort` (string, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string | null, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Aelfric Eden deals" do?

List the products on sale at the Aelfric Eden store (aelfriceden.com), from the sale page of its menu, one page at a time (up to 12 products each), with price, struck-through price and discount label. Also returns the sale pages found in the menu as tabs: pass a tab id back to read that page. The list is empty when the sale page has no product.

### How do I automatically list Aelfric Eden deals on aelfriceden.com?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/list_deals

### Is there a aelfriceden.com API to list Aelfric Eden deals?

You do not need one. "List Aelfric Eden deals" drives the real aelfriceden.com pages in a browser, so it works whether or not aelfriceden.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to aelfriceden.com?

No. It only uses pages of aelfriceden.com that are reachable without signing in.

### Does it change anything on aelfriceden.com, or only read data?

It only reads. It looks things up on aelfriceden.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aelfriceden.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aelfriceden.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aelfriceden.com/list_deals
