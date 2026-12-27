# List CDON deals

Automatically list CDON deals on cdon.se. List the products of a cdon.se (Sweden) campaign page: the sale its home page leads with (for example Winter Deals) and its sections, Nice Price and the other campaigns the home page links to. Returns tabs (each campaign or section the home page links to, with its name and the id to pass back as tab), the tab read, its total, and deals: one page of up to 48 products, each with url, id, name, brand, price, list_price (the "Tidigare lägsta pris" the page shows, null when it shows none), discount, pictures, rating, review count and delivery date. Without tab, the first campaign of the home page is read. A campaign that has ended throws an error with cause not_found.

- Site: cdon.se
- Address: `reduck/cdon.se/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdon.se/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdon.se/list_deals
```

## Input

- `tab` (string, optional): The id of a campaign from tabs, e.g. winter-deals, winter-deals/gaming or nice-price. Default: the first campaign the home page links to.
- `page` (integer, optional): Page of the campaign, 48 products a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List CDON deals" do?

List the products of a cdon.se (Sweden) campaign page: the sale its home page leads with (for example Winter Deals) and its sections, Nice Price and the other campaigns the home page links to. Returns tabs (each campaign or section the home page links to, with its name and the id to pass back as tab), the tab read, its total, and deals: one page of up to 48 products, each with url, id, name, brand, price, list_price (the "Tidigare lägsta pris" the page shows, null when it shows none), discount, pictures, rating, review count and delivery date. Without tab, the first campaign of the home page is read. A campaign that has ended throws an error with cause not_found.

### How do I automatically list CDON deals on cdon.se?

Ask an AI agent connected to Reduck to run reduck/cdon.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/list_deals

### Is there a cdon.se API to list CDON deals?

You do not need one. "List CDON deals" drives the real cdon.se pages in a browser, so it works whether or not cdon.se offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to cdon.se?

No. It only uses pages of cdon.se that are reachable without signing in.

### Does it change anything on cdon.se, or only read data?

It only reads. It looks things up on cdon.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdon.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdon.se/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdon.se/list_deals
