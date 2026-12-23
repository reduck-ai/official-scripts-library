# List JYSK Romania deals

Automatically list JYSK Romania deals on jysk.ro. List the products of jysk.ro's campaign page (Campanie: all current promotions), 36 a page in the site's order: each product's id, name, URL, price and price before the discount in lei, discount percent, offer dates, labels, rating, pictures, brand and stock lines. Also returns the total count and the deals places of the site in tabs. An empty list when no campaign runs.

- Site: jysk.ro
- Address: `reduck/jysk.ro/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jysk.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jysk.ro/list_deals
```

## Input

- `tab` (string, optional): A deals place of the site, by its id from tabs. Default: campanie, the page of all current promotions.
- `page` (integer, optional): Result page, 36 products a page. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List JYSK Romania deals" do?

List the products of jysk.ro's campaign page (Campanie: all current promotions), 36 a page in the site's order: each product's id, name, URL, price and price before the discount in lei, discount percent, offer dates, labels, rating, pictures, brand and stock lines. Also returns the total count and the deals places of the site in tabs. An empty list when no campaign runs.

### How do I automatically list JYSK Romania deals on jysk.ro?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/list_deals

### Is there a jysk.ro API to list JYSK Romania deals?

You do not need one. "List JYSK Romania deals" drives the real jysk.ro pages in a browser, so it works whether or not jysk.ro offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to jysk.ro?

No. It only uses pages of jysk.ro that are reachable without signing in.

### Does it change anything on jysk.ro, or only read data?

It only reads. It looks things up on jysk.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jysk.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jysk.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jysk.ro/list_deals
