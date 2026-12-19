# List Belk deals

Automatically list Belk deals on belk.com. List the products Belk (belk.com, US) sells below their regular price, from its Clearance page, 60 a page: id, name, brand, link, sale price and price before the discount in USD, rating, badge, promotions and colors, plus the deals places in tabs. Pass a tab id to read that place. A page past the last one gives an empty list.

- Site: belk.com
- Address: `reduck/belk.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belk.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belk.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, by its id from tabs: clearance (Belk's Clearance page).
- `page` (integer, optional): Results page, 60 products a page.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `url` (string, optional)
- `total_text` (string | null, optional)

## FAQ

### What does "List Belk deals" do?

List the products Belk (belk.com, US) sells below their regular price, from its Clearance page, 60 a page: id, name, brand, link, sale price and price before the discount in USD, rating, badge, promotions and colors, plus the deals places in tabs. Pass a tab id to read that place. A page past the last one gives an empty list.

### How do I automatically list Belk deals on belk.com?

Ask an AI agent connected to Reduck to run reduck/belk.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/list_deals

### Is there a belk.com API to list Belk deals?

You do not need one. "List Belk deals" drives the real belk.com pages in a browser, so it works whether or not belk.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_text.

### Do I need to be logged in to belk.com?

No. It only uses pages of belk.com that are reachable without signing in.

### Does it change anything on belk.com, or only read data?

It only reads. It looks things up on belk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belk.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belk.com/list_deals
