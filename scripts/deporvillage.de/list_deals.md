# List deporvillage.de deals

Automatically list deporvillage.de deals on deporvillage.de. Lists the reduced products of the deporvillage.de outlet, or of the outlet of one sport, one page at a time, with price, recommended price, sizes and stock.

- Site: deporvillage.de
- Address: `reduck/deporvillage.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/list_deals
```

## Input

- `tab` (string, optional): The id of an outlet from `tabs`, e.g. "radfahren-sale". Without it, the script reads the whole outlet (/sale).
- `cursor` (string, optional): The next_cursor of a previous result, to read the next page.

## Output

- `tab` (string | null, optional): Null when the script read the whole outlet (/sale).
- `url` (string, optional)
- `name` (string, optional): The name of the outlet page.
- `page` (integer, optional)
- `tabs` (array, optional): The sections the outlet page links to. Without a tab, these are the outlets of each sport.
- `deals` (array, optional): The products of this page that sell below their recommended price, in the order of the site.
- `total` (integer, optional): The number of products of the outlet page, all pages, reduced or not.
- `next_cursor` (string | null, optional)

## FAQ

### What does "List deporvillage.de deals" do?

Lists the reduced products of the deporvillage.de outlet, or of the outlet of one sport, one page at a time, with price, recommended price, sizes and stock.

### How do I automatically list deporvillage.de deals on deporvillage.de?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/list_deals

### Is there a deporvillage.de API to list deporvillage.de deals?

You do not need one. "List deporvillage.de deals" drives the real deporvillage.de pages in a browser, so it works whether or not deporvillage.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, name, page, tabs, deals, total, next_cursor.

### Do I need to be logged in to deporvillage.de?

No. It only uses pages of deporvillage.de that are reachable without signing in.

### Does it change anything on deporvillage.de, or only read data?

It only reads. It looks things up on deporvillage.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.de/list_deals
