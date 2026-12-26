# List Hebe.pl deals

Automatically list Hebe.pl deals on hebe.pl. Lists the products on promotion at the Hebe.pl drugstore (Poland), one page at a time, each with its price in PLN, regular price and 30-day lowest price, plus the promotion sections the page links to (tabs). Pass a tab id to read one promotion only, and next_start to read the next page.

- Site: hebe.pl
- Address: `reduck/hebe.pl/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hebe.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hebe.pl/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion from `tabs`. Omit for all promotions.
- `start` (integer, optional): Where the page starts: `next_start` of the previous page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `total` (integer | null, optional)
- `next_start` (integer | null, optional)

## FAQ

### What does "List Hebe.pl deals" do?

Lists the products on promotion at the Hebe.pl drugstore (Poland), one page at a time, each with its price in PLN, regular price and 30-day lowest price, plus the promotion sections the page links to (tabs). Pass a tab id to read one promotion only, and next_start to read the next page.

### How do I automatically list Hebe.pl deals on hebe.pl?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/list_deals

### Is there a hebe.pl API to list Hebe.pl deals?

You do not need one. "List Hebe.pl deals" drives the real hebe.pl pages in a browser, so it works whether or not hebe.pl offers an API for this.

### What information do I need to provide?

Optional: tab, start.

### What does it return?

It returns tab, tabs, deals, total, next_start.

### Do I need to be logged in to hebe.pl?

No. It only uses pages of hebe.pl that are reachable without signing in.

### Does it change anything on hebe.pl, or only read data?

It only reads. It looks things up on hebe.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hebe.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hebe.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hebe.pl/list_deals
