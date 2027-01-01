# List CEF deals

Automatically list CEF deals on cef.co.uk. List the products of CEF's (cef.co.uk) deals pages, linked from its menu: Clearance (the default) and Offers. Returns tabs (each deals page with its id, to pass back as tab), the tab read, total, has_next_page, currency (GBP) and deals, each with id, url, name, brand, codes, price including VAT, price_ex_vat, list_price when a sale price shows, bulk savings, clearance flag, picture, availability, stock level, Trustpilot rating and review count. An empty list means the page lists nothing today.

- Site: cef.co.uk
- Address: `reduck/cef.co.uk/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cef.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id in tabs: clearance or offers.
- `page` (integer, optional): Result page, 48 products a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List CEF deals" do?

List the products of CEF's (cef.co.uk) deals pages, linked from its menu: Clearance (the default) and Offers. Returns tabs (each deals page with its id, to pass back as tab), the tab read, total, has_next_page, currency (GBP) and deals, each with id, url, name, brand, codes, price including VAT, price_ex_vat, list_price when a sale price shows, bulk savings, clearance flag, picture, availability, stock level, Trustpilot rating and review count. An empty list means the page lists nothing today.

### How do I automatically list CEF deals on cef.co.uk?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/list_deals

### Is there a cef.co.uk API to list CEF deals?

You do not need one. "List CEF deals" drives the real cef.co.uk pages in a browser, so it works whether or not cef.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to cef.co.uk?

No. It only uses pages of cef.co.uk that are reachable without signing in.

### Does it change anything on cef.co.uk, or only read data?

It only reads. It looks things up on cef.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cef.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cef.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cef.co.uk/list_deals
