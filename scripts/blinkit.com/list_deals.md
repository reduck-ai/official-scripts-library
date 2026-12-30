# List blinkit deals

Automatically list blinkit deals on blinkit.com. List the products of one category of blinkit.com (India) in the store's own order by discount, biggest first, ten at a time: each product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture, stock and delivery time. blinkit has no deals page, so the deals are read from its categories: pass a tab id from tabs (a subcategory such as Peanut Butter) to read that one; without it, Dairy, Bread & Eggs > Milk is read. The products sold below their MRP come first; one that is not reduced has list_price null, and those out of stock come last. Pass next_cursor back as cursor for the next ten products; it is null after the last. Prices and stock are those of the store that serves blinkit's default area, in Gurugram.

- Site: blinkit.com
- Address: `reduck/blinkit.com/list_deals`
- Updated: 2026-12-28 (v4)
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
- `deals` (array, required): In blinkit's order by discount, biggest first. After the last reduced product come those sold at their MRP, whose list_price is null, then those out of stock.
- `next_cursor` (string | null, required)
- `currency` (string, optional)
- `tab_label` (string | null, optional)
- `products_read` (integer, optional): How many products this page holds, reduced or not.
- `total_products` (integer | null, optional)

## FAQ

### What does "List blinkit deals" do?

List the products of one category of blinkit.com (India) in the store's own order by discount, biggest first, ten at a time: each product's id, link, name, brand, unit, price and MRP in rupees, discount label, picture, stock and delivery time. blinkit has no deals page, so the deals are read from its categories: pass a tab id from tabs (a subcategory such as Peanut Butter) to read that one; without it, Dairy, Bread & Eggs > Milk is read. The products sold below their MRP come first; one that is not reduced has list_price null, and those out of stock come last. Pass next_cursor back as cursor for the next ten products; it is null after the last. Prices and stock are those of the store that serves blinkit's default area, in Gurugram.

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
