# List American Eagle deals

Automatically list American Eagle deals on ae.com. List the clearance products of American Eagle (ae.com, US store), one page of 30 at a time: each product's id (Get American Eagle product takes it), link, name, brand, price and struck-through price before the discount, images, colors and badges. tabs lists the clearance sections of the site's menu (Women's Clearance, Men's Clearance, their jeans, tops, shoes and more), each with its id: pass one back as tab to read that section; without it, Women's Clearance is read. Also takes the sort orders and filters (size, color, price) that the section offers, by the values sorts and filters return. Pass next_cursor back as cursor for the next page; it is null on the last one. The cards show no rating, stock or delivery line, so these fields are null.

- Site: ae.com
- Address: `reduck/ae.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ae.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ae.com/list_deals
```

## Input

- `tab` (string, optional): A clearance section, by its id from tabs, e.g. clrmens. Omit for the first one, Women's Clearance.
- `sort` (string, optional): A value from sorts, e.g. "sale_price_AEO_US asc". Omit for the site's default.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `filters` (array, optional): Values from filters, e.g. "Color:white". Values of one filter are alternatives; different filters all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `sorts` (array, optional)
- `filters` (array, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List American Eagle deals" do?

List the clearance products of American Eagle (ae.com, US store), one page of 30 at a time: each product's id (Get American Eagle product takes it), link, name, brand, price and struck-through price before the discount, images, colors and badges. tabs lists the clearance sections of the site's menu (Women's Clearance, Men's Clearance, their jeans, tops, shoes and more), each with its id: pass one back as tab to read that section; without it, Women's Clearance is read. Also takes the sort orders and filters (size, color, price) that the section offers, by the values sorts and filters return. Pass next_cursor back as cursor for the next page; it is null on the last one. The cards show no rating, stock or delivery line, so these fields are null.

### How do I automatically list American Eagle deals on ae.com?

Ask an AI agent connected to Reduck to run reduck/ae.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/list_deals

### Is there a ae.com API to list American Eagle deals?

You do not need one. "List American Eagle deals" drives the real ae.com pages in a browser, so it works whether or not ae.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters.

### What does it return?

It returns tab, url, tabs, deals, sorts, filters, next_cursor, total_results.

### Do I need to be logged in to ae.com?

No. It only uses pages of ae.com that are reachable without signing in.

### Does it change anything on ae.com, or only read data?

It only reads. It looks things up on ae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ae.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ae.com/list_deals
