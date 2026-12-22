# List Elgiganten deals

Automatically list Elgiganten deals on elgiganten.se. List the products on offer at elgiganten.se (Sweden), from its current campaign page (Aktuell kampanj), 48 per page in the page's order: article number, name, link, price and earlier price in SEK, the saving and campaign line the card shows, picture, rating, review count and stock line. tabs lists the campaign's sections (TV, mobiles, computers, gaming...) with their product counts: pass a tab's id as tab to read that section only. has_next_page says when to ask the next page.

- Site: elgiganten.se
- Address: `reduck/elgiganten.se/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.se/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/list_deals
```

## Input

- `tab` (string, optional): The id of a section from tabs, e.g. aktuell-kampanj/lego. Default: the whole current campaign.
- `page` (integer, optional): Result page, 48 products each.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Elgiganten deals" do?

List the products on offer at elgiganten.se (Sweden), from its current campaign page (Aktuell kampanj), 48 per page in the page's order: article number, name, link, price and earlier price in SEK, the saving and campaign line the card shows, picture, rating, review count and stock line. tabs lists the campaign's sections (TV, mobiles, computers, gaming...) with their product counts: pass a tab's id as tab to read that section only. has_next_page says when to ask the next page.

### How do I automatically list Elgiganten deals on elgiganten.se?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/list_deals

### Is there a elgiganten.se API to list Elgiganten deals?

You do not need one. "List Elgiganten deals" drives the real elgiganten.se pages in a browser, so it works whether or not elgiganten.se offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to elgiganten.se?

No. It only uses pages of elgiganten.se that are reachable without signing in.

### Does it change anything on elgiganten.se, or only read data?

It only reads. It looks things up on elgiganten.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.se/list_deals
