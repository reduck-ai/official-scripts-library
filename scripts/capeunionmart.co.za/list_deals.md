# List Cape Union Mart deals

Automatically list Cape Union Mart deals on capeunionmart.co.za. List the reduced products of capeunionmart.co.za (South Africa) and its deals pages. Without tab, reads the site's sale (Save The Buck) when it runs, else its clearance deals. Returns tab, url, total, page, has_next_page, currency (ZAR), deals (each product with id, url, name, brand, color, price, list_price: the struck-through price, null when the product is in a deals page without a reduced price, badges and images) and tabs: the deals pages of the site's menu (Save The Buck, Deals and their sections), each with its name and the id to pass back as tab.

- Site: capeunionmart.co.za
- Address: `reduck/capeunionmart.co.za/list_deals`
- Updated: 2026-12-26 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/capeunionmart.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/list_deals
```

## Input

- `tab` (string, optional): A deals page, by an id of tabs from an earlier run, e.g. "save-the-buck-men" or "deals-clearance-gear". Default: the sale when it runs, else the clearance.
- `page` (integer, optional): Result page.
- `limit` (integer, optional): Products per page (the site shows 48).

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `url` (string, optional)
- `page` (integer, optional)
- `total` (integer, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Cape Union Mart deals" do?

List the reduced products of capeunionmart.co.za (South Africa) and its deals pages. Without tab, reads the site's sale (Save The Buck) when it runs, else its clearance deals. Returns tab, url, total, page, has_next_page, currency (ZAR), deals (each product with id, url, name, brand, color, price, list_price: the struck-through price, null when the product is in a deals page without a reduced price, badges and images) and tabs: the deals pages of the site's menu (Save The Buck, Deals and their sections), each with its name and the id to pass back as tab.

### How do I automatically list Cape Union Mart deals on capeunionmart.co.za?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/list_deals

### Is there a capeunionmart.co.za API to list Cape Union Mart deals?

You do not need one. "List Cape Union Mart deals" drives the real capeunionmart.co.za pages in a browser, so it works whether or not capeunionmart.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to capeunionmart.co.za?

No. It only uses pages of capeunionmart.co.za that are reachable without signing in.

### Does it change anything on capeunionmart.co.za, or only read data?

It only reads. It looks things up on capeunionmart.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/capeunionmart.co.za/list_deals
