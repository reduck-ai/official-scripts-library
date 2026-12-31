# List Accessories4less deals

Automatically list Accessories4less deals on accessories4less.com. List the products accessories4less.com, a US home audio shop, sells below their regular price, from the product sections of its home page (Hot Specials, New Arrivals). Returns deals (id, url, name, brand, price, list_price, discount, condition, sold_out, images and the other product fields) and tabs, the sections of the home page with their id. Pass tab to read one section; without it, every section is read and each product is listed once. deals is empty when no section shows a reduced price today.

- Site: accessories4less.com
- Address: `reduck/accessories4less.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/accessories4less.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/list_deals
```

## Input

- `tab` (string, optional): The id of one section, from tabs (for example hot-specials). Default: every section.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Accessories4less deals" do?

List the products accessories4less.com, a US home audio shop, sells below their regular price, from the product sections of its home page (Hot Specials, New Arrivals). Returns deals (id, url, name, brand, price, list_price, discount, condition, sold_out, images and the other product fields) and tabs, the sections of the home page with their id. Pass tab to read one section; without it, every section is read and each product is listed once. deals is empty when no section shows a reduced price today.

### How do I automatically list Accessories4less deals on accessories4less.com?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/list_deals

### Is there a accessories4less.com API to list Accessories4less deals?

You do not need one. "List Accessories4less deals" drives the real accessories4less.com pages in a browser, so it works whether or not accessories4less.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, tabs, deals, currency.

### Do I need to be logged in to accessories4less.com?

No. It only uses pages of accessories4less.com that are reachable without signing in.

### Does it change anything on accessories4less.com, or only read data?

It only reads. It looks things up on accessories4less.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/accessories4less.com/list_deals
