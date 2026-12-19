# List AllYourGames.nl deals

Automatically list AllYourGames.nl deals on allyourgames.nl. List the products of the deals pages of the AllYourGames.nl games shop (for example "KERST DEALS"), one page at a time: name, URL, price in euros, price before discount when the card shows one, pictures, labels as the shop writes them, stock line and delivery line. Returns the deals pages the shop has now in tabs; pass a tab id to read that page, else the first one is read. When the shop has no deals page now, deals and tabs are empty. When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: allyourgames.nl
- Address: `reduck/allyourgames.nl/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allyourgames.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs. Omit for the first one.
- `page` (integer, optional): Page of the deals page; pages says how many there are.
- `sort` (string, optional): Sort order, as the shop offers it.
- `limit` (integer, optional): Products per page, as the shop offers.

## Output

- `tab` (string | null, required)
- `url` (string | null, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `pages` (integer, required)
- `total` (integer, required)
- `currency` (string, required)

## FAQ

### What does "List AllYourGames.nl deals" do?

List the products of the deals pages of the AllYourGames.nl games shop (for example "KERST DEALS"), one page at a time: name, URL, price in euros, price before discount when the card shows one, pictures, labels as the shop writes them, stock line and delivery line. Returns the deals pages the shop has now in tabs; pass a tab id to read that page, else the first one is read. When the shop has no deals page now, deals and tabs are empty. When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list AllYourGames.nl deals on allyourgames.nl?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/list_deals

### Is there a allyourgames.nl API to list AllYourGames.nl deals?

You do not need one. "List AllYourGames.nl deals" drives the real allyourgames.nl pages in a browser, so it works whether or not allyourgames.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, pages, total, currency.

### Do I need to be logged in to allyourgames.nl?

No. It only uses pages of allyourgames.nl that are reachable without signing in.

### Does it change anything on allyourgames.nl, or only read data?

It only reads. It looks things up on allyourgames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allyourgames.nl/list_deals
