# List franprix promotions

Automatically list franprix promotions on franprix.fr. Lists the store promotions of franprix.fr by department, 16 per page: price, price before discount, loyalty-card cashback, offer types, badges and dates. The departments come back as tabs.

- Site: franprix.fr
- Address: `reduck/franprix.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/franprix.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/franprix.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a department from `tabs`, e.g. "boissons". A sub-department slug is accepted too. Without it, the script reads the first department of the site menu.
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page of 16 promotions.

## Output

- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `tabs` (array, optional): The departments of the site.
- `deals` (array, optional)
- `total` (integer, optional): The number of promotions in the tab.
- `page_count` (integer, optional)
- `next_cursor` (string | null, optional)

## FAQ

### What does "List franprix promotions" do?

Lists the store promotions of franprix.fr by department, 16 per page: price, price before discount, loyalty-card cashback, offer types, badges and dates. The departments come back as tabs.

### How do I automatically list franprix promotions on franprix.fr?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/list_deals

### Is there a franprix.fr API to list franprix promotions?

You do not need one. "List franprix promotions" drives the real franprix.fr pages in a browser, so it works whether or not franprix.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, total, page_count, next_cursor.

### Do I need to be logged in to franprix.fr?

No. It only uses pages of franprix.fr that are reachable without signing in.

### Does it change anything on franprix.fr, or only read data?

It only reads. It looks things up on franprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/franprix.fr/list_deals
