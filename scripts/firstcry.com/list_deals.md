# List FirstCry deals

Automatically list FirstCry deals on firstcry.com. List the reduced products of FirstCry India's sale pages (its "top offers", such as the Mom of All Sales), about 20 at a time as the page first shows them: name, link and id (for Get FirstCry product), sale price and MRP in rupees, discount as the card writes it, Club price, rating, rating count, badges and pictures. Returns the sale pages linked from FirstCry's menu in tabs, each with its label and an id: pass an id back as tab to read that page; without tab the first one is read. The sale pages change with FirstCry's events. Delivery and stock need a pincode, so they come back null.

- Site: firstcry.com
- Address: `reduck/firstcry.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/firstcry.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/firstcry.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs of an earlier call (e.g. "moid=53063&discount=50-62&gender=boy,unisex"). Omit for the first sale page of FirstCry's menu.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_results` (integer | null, required): The item count the page shows next to its title.
- `title` (string | null, optional)

## FAQ

### What does "List FirstCry deals" do?

List the reduced products of FirstCry India's sale pages (its "top offers", such as the Mom of All Sales), about 20 at a time as the page first shows them: name, link and id (for Get FirstCry product), sale price and MRP in rupees, discount as the card writes it, Club price, rating, rating count, badges and pictures. Returns the sale pages linked from FirstCry's menu in tabs, each with its label and an id: pass an id back as tab to read that page; without tab the first one is read. The sale pages change with FirstCry's events. Delivery and stock need a pincode, so they come back null.

### How do I automatically list FirstCry deals on firstcry.com?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/list_deals

### Is there a firstcry.com API to list FirstCry deals?

You do not need one. "List FirstCry deals" drives the real firstcry.com pages in a browser, so it works whether or not firstcry.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency, total_results.

### Do I need to be logged in to firstcry.com?

No. It only uses pages of firstcry.com that are reachable without signing in.

### Does it change anything on firstcry.com, or only read data?

It only reads. It looks things up on firstcry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/firstcry.com/list_deals
