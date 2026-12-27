# List bug.co.il deals

Automatically list bug.co.il deals on bug.co.il. The deals of the Israeli electronics store BUG (bug.co.il). tabs lists the sales of its deals page ("מבצעים והנחות"), each with its name and id. Pass an id as tab to read that sale's products; without tab, the first sale is read. deals are the products of that sale page, one page of them (has_next_page says when to go on), each with its price in shekels, the price before the discount when the card shows one, its picture and its sale sticker. A sale page with no product returns deals empty.

- Site: bug.co.il
- Address: `reduck/bug.co.il/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bug.co.il/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bug.co.il/list_deals
```

## Input

- `tab` (string, optional): The id of a sale, from tabs (for example sale/razer/decembersale/2026). Default: the first sale of the deals page.
- `page` (integer, optional): Page of the sale's products.

## Output

- `tab` (string, required): The id of the sale read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sales of the deals page, in its order. Empty when tab was given (the deals page is not read then).
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab_name` (string | null, optional): The sale's title as its page writes it.

## FAQ

### What does "List bug.co.il deals" do?

The deals of the Israeli electronics store BUG (bug.co.il). tabs lists the sales of its deals page ("מבצעים והנחות"), each with its name and id. Pass an id as tab to read that sale's products; without tab, the first sale is read. deals are the products of that sale page, one page of them (has_next_page says when to go on), each with its price in shekels, the price before the discount when the card shows one, its picture and its sale sticker. A sale page with no product returns deals empty.

### How do I automatically list bug.co.il deals on bug.co.il?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/list_deals

### Is there a bug.co.il API to list bug.co.il deals?

You do not need one. "List bug.co.il deals" drives the real bug.co.il pages in a browser, so it works whether or not bug.co.il offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_name, has_next_page.

### Do I need to be logged in to bug.co.il?

No. It only uses pages of bug.co.il that are reachable without signing in.

### Does it change anything on bug.co.il, or only read data?

It only reads. It looks things up on bug.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bug.co.il/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bug.co.il/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bug.co.il/list_deals
