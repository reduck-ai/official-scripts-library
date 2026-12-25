# List Elgiganten Denmark deals

Automatically list Elgiganten Denmark deals on elgiganten.dk. List the products on offer at elgiganten.dk (Denmark), from its deals page (Ugens tilbud), 48 per page in the page's order: article number, name, link, price and earlier price in DKK, the saving and campaign line the card shows, picture, rating, review count, stock line, brand and seller. tabs lists the deals page's sections (computers, mobiles, TV, appliances, gaming, LEGO...) with their product counts: pass a tab's id as tab to read that section only. has_next_page says when to ask the next page.

- Site: elgiganten.dk
- Address: `reduck/elgiganten.dk/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.dk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/list_deals
```

## Input

- `tab` (string, optional): The id of a section from tabs, e.g. tilbud/gaming. Default: the whole deals page.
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

### What does "List Elgiganten Denmark deals" do?

List the products on offer at elgiganten.dk (Denmark), from its deals page (Ugens tilbud), 48 per page in the page's order: article number, name, link, price and earlier price in DKK, the saving and campaign line the card shows, picture, rating, review count, stock line, brand and seller. tabs lists the deals page's sections (computers, mobiles, TV, appliances, gaming, LEGO...) with their product counts: pass a tab's id as tab to read that section only. has_next_page says when to ask the next page.

### How do I automatically list Elgiganten Denmark deals on elgiganten.dk?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/list_deals

### Is there a elgiganten.dk API to list Elgiganten Denmark deals?

You do not need one. "List Elgiganten Denmark deals" drives the real elgiganten.dk pages in a browser, so it works whether or not elgiganten.dk offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to elgiganten.dk?

No. It only uses pages of elgiganten.dk that are reachable without signing in.

### Does it change anything on elgiganten.dk, or only read data?

It only reads. It looks things up on elgiganten.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.dk/list_deals
