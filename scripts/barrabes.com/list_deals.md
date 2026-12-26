# List Barrabes outlet deals

Automatically list Barrabes outlet deals on barrabes.com. The reduced products of barrabes.com's Outlet: its sale campaigns in tabs (each with its name, its "up to" discount and when it ends), and the products of one campaign in deals, each with its id and URL (for get-product), name, brand, price and price before the discount, discount badge, stock badge such as last units, sizes and picture. Pass a tab id from tabs to read that campaign; without it, the first campaign of the Outlet page. Returns the first page of the campaign (about 60 products) and its product count. Campaigns change often; a tab that no longer exists is refused.

- Site: barrabes.com
- Address: `reduck/barrabes.com/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barrabes.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barrabes.com/list_deals
```

## Input

- `tab` (string, optional): A campaign of the Outlet, by its id from tabs (for example o-2487). Omit for the first campaign of the Outlet page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `ends` (string | null, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `complete` (boolean, optional)
- `currency` (string, optional)

## FAQ

### What does "List Barrabes outlet deals" do?

The reduced products of barrabes.com's Outlet: its sale campaigns in tabs (each with its name, its "up to" discount and when it ends), and the products of one campaign in deals, each with its id and URL (for get-product), name, brand, price and price before the discount, discount badge, stock badge such as last units, sizes and picture. Pass a tab id from tabs to read that campaign; without it, the first campaign of the Outlet page. Returns the first page of the campaign (about 60 products) and its product count. Campaigns change often; a tab that no longer exists is refused.

### How do I automatically list Barrabes outlet deals on barrabes.com?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/list_deals

### Is there a barrabes.com API to list Barrabes outlet deals?

You do not need one. "List Barrabes outlet deals" drives the real barrabes.com pages in a browser, so it works whether or not barrabes.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, ends, tabs, deals, title, total, complete, currency.

### Do I need to be logged in to barrabes.com?

No. It only uses pages of barrabes.com that are reachable without signing in.

### Does it change anything on barrabes.com, or only read data?

It only reads. It looks things up on barrabes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barrabes.com/list_deals
