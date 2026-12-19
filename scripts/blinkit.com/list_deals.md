# List blinkit deals

Automatically list blinkit deals on blinkit.com. List the products blinkit.com (India) sells below their MRP in one of its category listings, ten listed products at a time: each reduced product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture and stock. blinkit has no deals page, so the deals are read from its categories: pass a tab id from tabs (a subcategory such as Peanut Butter) to read that one; without it, Dairy, Bread & Eggs > Milk is read. Pass next_cursor back as cursor for the next ten products; it is null after the last. A page can hold no deal, then deals is empty and next_cursor goes on. Prices and stock are those of the store that serves the browser's area. When blinkit refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: blinkit.com
- Address: `reduck/blinkit.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blinkit.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blinkit.com/list_deals
```

## Input

- `tab` (string, optional): A subcategory to read, by its id from tabs (for example OTg3NjU0MzIxMjM0NTMzNDg=:11639). Omit for the first subcategory of blinkit's first category.
- `cursor` (string, optional): next_cursor of the previous page, with the same tab. Omit for the first page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (string | null, required)
- `currency` (string, optional)
- `tab_label` (string | null, optional)
- `products_read` (integer, optional): How many listed products this page read, reduced or not.
- `total_products` (integer | null, optional)

## FAQ

### What does "List blinkit deals" do?

List the products blinkit.com (India) sells below their MRP in one of its category listings, ten listed products at a time: each reduced product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture and stock. blinkit has no deals page, so the deals are read from its categories: pass a tab id from tabs (a subcategory such as Peanut Butter) to read that one; without it, Dairy, Bread & Eggs > Milk is read. Pass next_cursor back as cursor for the next ten products; it is null after the last. A page can hold no deal, then deals is empty and next_cursor goes on. Prices and stock are those of the store that serves the browser's area. When blinkit refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list blinkit deals on blinkit.com?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/list_deals

### Is there a blinkit.com API to list blinkit deals?

You do not need one. "List blinkit deals" drives the real blinkit.com pages in a browser, so it works whether or not blinkit.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, currency, tab_label, next_cursor, products_read, total_products.

### Do I need to be logged in to blinkit.com?

No. It only uses pages of blinkit.com that are reachable without signing in.

### Does it change anything on blinkit.com, or only read data?

It only reads. It looks things up on blinkit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blinkit.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blinkit.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blinkit.com/list_deals
