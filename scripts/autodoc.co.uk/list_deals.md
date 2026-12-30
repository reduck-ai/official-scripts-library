# List AUTODOC UK deals

Automatically list AUTODOC UK deals on autodoc.co.uk. The current deals of autodoc.co.uk (AUTODOC UK, its "Deals %" page): the promotions it shows, in tabs, and the products of one of them, 20 a page, with price in GBP, recommended retail price and discount when shown, delivery date, free shipping, pictures, rating and seller. Without tab, reads the first promotion. A promotion can hold products with no recommended retail price: their list_price is null. Promotions change with each sale, so take a tab id from tabs. When the deals page has no promotion, tabs and deals are empty.

- Site: autodoc.co.uk
- Address: `reduck/autodoc.co.uk/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion, from tabs. Default: the first one.
- `page` (integer, optional): Page of the promotion, 20 products each. A page after the last one is refused.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `last_page` (integer, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List AUTODOC UK deals" do?

The current deals of autodoc.co.uk (AUTODOC UK, its "Deals %" page): the promotions it shows, in tabs, and the products of one of them, 20 a page, with price in GBP, recommended retail price and discount when shown, delivery date, free shipping, pictures, rating and seller. Without tab, reads the first promotion. A promotion can hold products with no recommended retail price: their list_price is null. Promotions change with each sale, so take a tab id from tabs. When the deals page has no promotion, tabs and deals are empty.

### How do I automatically list AUTODOC UK deals on autodoc.co.uk?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/list_deals

### Is there a autodoc.co.uk API to list AUTODOC UK deals?

You do not need one. "List AUTODOC UK deals" drives the real autodoc.co.uk pages in a browser, so it works whether or not autodoc.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, last_page, has_next_page.

### Do I need to be logged in to autodoc.co.uk?

No. It only uses pages of autodoc.co.uk that are reachable without signing in.

### Does it change anything on autodoc.co.uk, or only read data?

It only reads. It looks things up on autodoc.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.co.uk/list_deals
