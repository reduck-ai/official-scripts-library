# List EQ3 deals

Automatically list EQ3 deals on eq3.com. List the products on sale at the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars): by default its Sale page, or one of its sale sections by the id from tabs (for example perfect-pairings or half-price-holiday; the sections change with EQ3's events). Each deal gives the name, URL, handle (the id get-product takes), sale price, the struck-through price, the discount label ("50% off") and the promotion name as the card shows them, the options line, picture, badge, type, designer and whether it is in stock. Returns tabs, the sale sections of the store's menu, each with its id and label. An empty deals list means the section holds no product today.

- Site: eq3.com
- Address: `reduck/eq3.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eq3.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eq3.com/list_deals
```

## Input

- `tab` (string, optional): A sale section by its id from tabs of an earlier call, e.g. "half-price-holiday". Default: sale, the Sale page, which holds every section.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List EQ3 deals" do?

List the products on sale at the EQ3 furniture store (eq3.com, Canadian store, prices in Canadian dollars): by default its Sale page, or one of its sale sections by the id from tabs (for example perfect-pairings or half-price-holiday; the sections change with EQ3's events). Each deal gives the name, URL, handle (the id get-product takes), sale price, the struck-through price, the discount label ("50% off") and the promotion name as the card shows them, the options line, picture, badge, type, designer and whether it is in stock. Returns tabs, the sale sections of the store's menu, each with its id and label. An empty deals list means the section holds no product today.

### How do I automatically list EQ3 deals on eq3.com?

Ask an AI agent connected to Reduck to run reduck/eq3.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/list_deals

### Is there a eq3.com API to list EQ3 deals?

You do not need one. "List EQ3 deals" drives the real eq3.com pages in a browser, so it works whether or not eq3.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency.

### Do I need to be logged in to eq3.com?

No. It only uses pages of eq3.com that are reachable without signing in.

### Does it change anything on eq3.com, or only read data?

It only reads. It looks things up on eq3.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eq3.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eq3.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eq3.com/list_deals
