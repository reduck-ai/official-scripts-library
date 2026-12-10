# List Cricket Wireless phone deals

Automatically list Cricket Wireless phone deals on cricketwireless.com. List the phones on Cricket Wireless's device deals page, one tab at a time: for each phone its SKU, brand, name, page URL, picture, the deal price with its label as Cricket writes it (for example "Starting at"), the original price from Cricket's product data, and the badges its card shows (for example "Online only"). Without a tab, it reads the page's default view (new customers, Android). Returns the tabs the page offers (new customers on Android or Apple, existing customers upgrading or adding a line), each with an id to pass back as tab; a tab Cricket does not have is refused. A deal price can require a new line, a number brought to Cricket or a given plan: the product page gives the terms. Deals is empty when the tab shows no phone.

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs of an earlier call (for example iphone, android, upgrade, add-a-line). Omit for the page's default view.

## Output

- `url` (string, required): The deals page that was read.
- `tabs` (array, required): The tabs the page offers, the one read first.
- `deals` (array, required): The phones of the tab, in the page's order.
- `tab` (string | null, optional): The id of the tab that was read.
- `currency` (string, optional): Currency of every price: USD.

## FAQ

### What does "List Cricket Wireless phone deals" do?

List the phones on Cricket Wireless's device deals page, one tab at a time: for each phone its SKU, brand, name, page URL, picture, the deal price with its label as Cricket writes it (for example "Starting at"), the original price from Cricket's product data, and the badges its card shows (for example "Online only"). Without a tab, it reads the page's default view (new customers, Android). Returns the tabs the page offers (new customers on Android or Apple, existing customers upgrading or adding a line), each with an id to pass back as tab; a tab Cricket does not have is refused. A deal price can require a new line, a number brought to Cricket or a given plan: the product page gives the terms. Deals is empty when the tab shows no phone.

### How do I automatically list Cricket Wireless phone deals on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_deals

### Is there a cricketwireless.com API to list Cricket Wireless phone deals?

You do not need one. "List Cricket Wireless phone deals" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It only reads. It looks things up on cricketwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/list_deals
