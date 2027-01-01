# List Consumer Cellular deals

Automatically list Consumer Cellular deals on consumercellular.com. List the phones and devices Consumer Cellular (consumercellular.com) sells on sale now, from its device listing filtered on sale: each item's name, brand, category, URL, image, sale price and struck-through regular price (as written and as numbers in USD), monthly payment option, the monthly service plan it needs on top, stock flag, free shipping line and colours. Returns the deals places of the shop in tabs (on-sale); pass one as tab. When nothing is on sale, deals is empty.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, by its id from tabs: on-sale, the device listing filtered on sale.

## Output

- `tab` (string, required): The place read.
- `url` (string, required): The page read.
- `tabs` (array, required): The deals places of the shop.
- `deals` (array, required): The devices on sale, in the listing's order.

## FAQ

### What does "List Consumer Cellular deals" do?

List the phones and devices Consumer Cellular (consumercellular.com) sells on sale now, from its device listing filtered on sale: each item's name, brand, category, URL, image, sale price and struck-through regular price (as written and as numbers in USD), monthly payment option, the monthly service plan it needs on top, stock flag, free shipping line and colours. Returns the deals places of the shop in tabs (on-sale); pass one as tab. When nothing is on sale, deals is empty.

### How do I automatically list Consumer Cellular deals on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_deals

### Is there a consumercellular.com API to list Consumer Cellular deals?

You do not need one. "List Consumer Cellular deals" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It only reads. It looks things up on consumercellular.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/list_deals
