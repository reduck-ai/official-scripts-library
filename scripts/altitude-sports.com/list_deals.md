# List Altitude Sports deals

Automatically list Altitude Sports deals on altitude-sports.com. List the products of the deals page of Altitude Sports (Canadian outdoor store, prices in CAD) that its menu highlights (for example Early Boxing Day Deals), 48 a page: each product's id, URL, name, brand, deal price, price before the discount, discount badge, picture, colours, rating and review count. Returns the deals pages of the menu in tabs; pass one's id as tab to read it. Optional sort, page and filters taken from the filters the result returns. Deal pages change with the store's sales.

- Site: altitude-sports.com
- Address: `reduck/altitude-sports.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altitude-sports.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example boxing-day). Omit for the first deals page of the menu.
- `page` (integer, optional): Page, 48 products a page.
- `sort` (string, optional): Sort of the store; featured by default.
- `filters` (object, optional): Filters as {filter id: [values]}, from filters of an earlier result, e.g. {"brand": ["Patagonia"]}.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_more` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Altitude Sports deals" do?

List the products of the deals page of Altitude Sports (Canadian outdoor store, prices in CAD) that its menu highlights (for example Early Boxing Day Deals), 48 a page: each product's id, URL, name, brand, deal price, price before the discount, discount badge, picture, colours, rating and review count. Returns the deals pages of the menu in tabs; pass one's id as tab to read it. Optional sort, page and filters taken from the filters the result returns. Deal pages change with the store's sales.

### How do I automatically list Altitude Sports deals on altitude-sports.com?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/list_deals

### Is there a altitude-sports.com API to list Altitude Sports deals?

You do not need one. "List Altitude Sports deals" drives the real altitude-sports.com pages in a browser, so it works whether or not altitude-sports.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, title, filters, currency, has_more, total_results.

### Do I need to be logged in to altitude-sports.com?

No. It only uses pages of altitude-sports.com that are reachable without signing in.

### Does it change anything on altitude-sports.com, or only read data?

It only reads. It looks things up on altitude-sports.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altitude-sports.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altitude-sports.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altitude-sports.com/list_deals
