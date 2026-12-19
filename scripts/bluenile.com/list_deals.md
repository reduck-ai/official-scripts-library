# List Blue Nile deals

Automatically list Blue Nile deals on bluenile.com. List the reduced jewelry on Blue Nile's deals page (the Sale link of its menu): the number of products Blue Nile states and the first ones the page shows (up to 32), each with its id, name, URL, price paid now, price before the discount, discount label, picture, rating and review count. Prices are in US dollars. Returns the deals page in tabs. When Blue Nile refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: bluenile.com
- Address: `reduck/bluenile.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bluenile.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bluenile.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: the deals page of Blue Nile's menu.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `title` (string | null, optional)

## FAQ

### What does "List Blue Nile deals" do?

List the reduced jewelry on Blue Nile's deals page (the Sale link of its menu): the number of products Blue Nile states and the first ones the page shows (up to 32), each with its id, name, URL, price paid now, price before the discount, discount label, picture, rating and review count. Prices are in US dollars. Returns the deals page in tabs. When Blue Nile refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Blue Nile deals on bluenile.com?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/list_deals

### Is there a bluenile.com API to list Blue Nile deals?

You do not need one. "List Blue Nile deals" drives the real bluenile.com pages in a browser, so it works whether or not bluenile.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, total, currency.

### Do I need to be logged in to bluenile.com?

No. It only uses pages of bluenile.com that are reachable without signing in.

### Does it change anything on bluenile.com, or only read data?

It only reads. It looks things up on bluenile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bluenile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bluenile.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bluenile.com/list_deals
