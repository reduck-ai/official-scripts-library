# List Cielo furniture deals

Automatically list Cielo furniture deals on cielo.co.za. Lists the products of one deals page of cielo.co.za, the South African furniture store, with their price and, when the card shows one, their price before the discount, and the deals pages of the site's sale menu in tabs. Pass a tab id to read that deals page; without one, the clearance sale is read, which has products of every category, or the first deals page of the menu when the clearance is gone or empty. An empty deals list means the page holds no product today.

- Site: cielo.co.za
- Address: `reduck/cielo.co.za/list_deals`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cielo.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/list_deals
```

## Input

- `tab` (string, optional): An id from tabs, such as clearance-sale.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Cielo furniture deals" do?

Lists the products of one deals page of cielo.co.za, the South African furniture store, with their price and, when the card shows one, their price before the discount, and the deals pages of the site's sale menu in tabs. Pass a tab id to read that deals page; without one, the clearance sale is read, which has products of every category, or the first deals page of the menu when the clearance is gone or empty. An empty deals list means the page holds no product today.

### How do I automatically list Cielo furniture deals on cielo.co.za?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/list_deals

### Is there a cielo.co.za API to list Cielo furniture deals?

You do not need one. "List Cielo furniture deals" drives the real cielo.co.za pages in a browser, so it works whether or not cielo.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to cielo.co.za?

No. It only uses pages of cielo.co.za that are reachable without signing in.

### Does it change anything on cielo.co.za, or only read data?

It only reads. It looks things up on cielo.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cielo.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cielo.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cielo.co.za/list_deals
