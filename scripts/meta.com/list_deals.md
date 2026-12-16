# List Meta Store deals

Automatically list Meta Store deals on meta.com. List the products the Meta Store (meta.com, US) sells now below their regular price, from its AI glasses shop page: each style's name as the card writes it, brand, URL, picture, sale price ("From" price) and original price in US dollars, its badge (for example "Holiday offer") and the number of variants. tabs lists the places the script reads, by id. When no sale runs, deals is empty. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: meta.com
- Address: `reduck/meta.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/meta.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/meta.com/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs. Default: the AI glasses shop page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)

## FAQ

### What does "List Meta Store deals" do?

List the products the Meta Store (meta.com, US) sells now below their regular price, from its AI glasses shop page: each style's name as the card writes it, brand, URL, picture, sale price ("From" price) and original price in US dollars, its badge (for example "Holiday offer") and the number of variants. tabs lists the places the script reads, by id. When no sale runs, deals is empty. When meta.com refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Meta Store deals on meta.com?

Ask an AI agent connected to Reduck to run reduck/meta.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/list_deals

### Is there a meta.com API to list Meta Store deals?

You do not need one. "List Meta Store deals" drives the real meta.com pages in a browser, so it works whether or not meta.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to meta.com?

No. It only uses pages of meta.com that are reachable without signing in.

### Does it change anything on meta.com, or only read data?

It only reads. It looks things up on meta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/meta.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/meta.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/meta.com/list_deals
