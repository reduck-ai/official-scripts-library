# List Cotton On deals

Automatically list Cotton On deals on cottonon.com. List the products of Cotton On's US deals pages (cottonon.com/US): by default its SALE page, or another deals page of its menu (holiday deals, offers, sale by department) by the id from tabs. One page of 60 products at a time: each product's id, URL, name, price, price before discount, promotion line, picture, rating and review count, with the page's total count. Returns the deals pages found in the site's menu in tabs. Prices are in US dollars. The deals pages change with the site's sales.

- Site: cottonon.com
- Address: `reduck/cottonon.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cottonon.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cottonon.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, e.g. co-sale/sale-womens or holideals. Omit for the SALE page (co-sale).
- `page` (integer, optional): Result page, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Omit for the page's own order.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List Cotton On deals" do?

List the products of Cotton On's US deals pages (cottonon.com/US): by default its SALE page, or another deals page of its menu (holiday deals, offers, sale by department) by the id from tabs. One page of 60 products at a time: each product's id, URL, name, price, price before discount, promotion line, picture, rating and review count, with the page's total count. Returns the deals pages found in the site's menu in tabs. Prices are in US dollars. The deals pages change with the site's sales.

### How do I automatically list Cotton On deals on cottonon.com?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/list_deals

### Is there a cottonon.com API to list Cotton On deals?

You do not need one. "List Cotton On deals" drives the real cottonon.com pages in a browser, so it works whether or not cottonon.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, has_next_page.

### Do I need to be logged in to cottonon.com?

No. It only uses pages of cottonon.com that are reachable without signing in.

### Does it change anything on cottonon.com, or only read data?

It only reads. It looks things up on cottonon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cottonon.com/list_deals
