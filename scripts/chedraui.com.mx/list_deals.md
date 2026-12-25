# List Chedraui deals

Automatically list Chedraui deals on chedraui.com.mx. List the products on promotion at chedraui.com.mx (Mexico), the site's own "Promoción" filter, one page at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, promotions, pictures and stock flag. The tabs are the site's departments that hold products on promotion, with their count: pass a tab's id to read that department only. Pass next_cursor back as cursor for the next page; it is null on the last page. An empty list means the site has no product on promotion there.

- Site: chedraui.com.mx
- Address: `reduck/chedraui.com.mx/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chedraui.com.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/list_deals
```

## Input

- `tab` (string, optional): A department, by its id from tabs (for example supermercado). Omit for every department.
- `sort` (string, optional): The order, as the site's sort menu offers it.
- `limit` (integer, optional): Products per page.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Chedraui deals" do?

List the products on promotion at chedraui.com.mx (Mexico), the site's own "Promoción" filter, one page at a time: each product's id, URL, name, brand, price and price before the discount in Mexican pesos, promotions, pictures and stock flag. The tabs are the site's departments that hold products on promotion, with their count: pass a tab's id to read that department only. Pass next_cursor back as cursor for the next page; it is null on the last page. An empty list means the site has no product on promotion there.

### How do I automatically list Chedraui deals on chedraui.com.mx?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/list_deals

### Is there a chedraui.com.mx API to list Chedraui deals?

You do not need one. "List Chedraui deals" drives the real chedraui.com.mx pages in a browser, so it works whether or not chedraui.com.mx offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor.

### What does it return?

It returns tab, tabs, deals, total, next_cursor.

### Do I need to be logged in to chedraui.com.mx?

No. It only uses pages of chedraui.com.mx that are reachable without signing in.

### Does it change anything on chedraui.com.mx, or only read data?

It only reads. It looks things up on chedraui.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chedraui.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chedraui.com.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chedraui.com.mx/list_deals
