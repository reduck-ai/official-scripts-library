# List celio.com deals

Automatically list celio.com deals on celio.com. List the products celio.com (France) sells now below their regular price, as its listings mark them with a struck-through price: name, URL, id, price and price before the discount in euros, pictures, rating and review count, colours and sizes. Tabs are the categories that hold reduced products; pass a tab's id to read that category only. Paging by page and limit. An empty list when celio.com has no reduced product today, or none in that tab.

- Site: celio.com
- Address: `reduck/celio.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/celio.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/celio.com/list_deals
```

## Input

- `tab` (string, optional): A category of reduced products, by its id from tabs (for example "Pulls"). Omit for every reduced product.
- `page` (integer, optional): The page of results, from 0.
- `limit` (integer, optional): Products per page.

## Output

- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `pages` (integer, required)
- `total` (integer, required)
- `tab` (string | null, optional)
- `next_cursor` (integer | null, optional)

## FAQ

### What does "List celio.com deals" do?

List the products celio.com (France) sells now below their regular price, as its listings mark them with a struck-through price: name, URL, id, price and price before the discount in euros, pictures, rating and review count, colours and sizes. Tabs are the categories that hold reduced products; pass a tab's id to read that category only. Paging by page and limit. An empty list when celio.com has no reduced product today, or none in that tab.

### How do I automatically list celio.com deals on celio.com?

Ask an AI agent connected to Reduck to run reduck/celio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/list_deals

### Is there a celio.com API to list celio.com deals?

You do not need one. "List celio.com deals" drives the real celio.com pages in a browser, so it works whether or not celio.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, limit.

### What does it return?

It returns tab, page, tabs, deals, pages, total, next_cursor.

### Do I need to be logged in to celio.com?

No. It only uses pages of celio.com that are reachable without signing in.

### Does it change anything on celio.com, or only read data?

It only reads. It looks things up on celio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/celio.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/celio.com/list_deals
