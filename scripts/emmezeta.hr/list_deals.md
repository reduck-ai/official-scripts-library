# List Emmezeta deals

Automatically list Emmezeta deals on emmezeta.hr. List the products of a deals page of the Emmezeta (emmezeta.hr) webshop, and the deals pages its "Akcije i promocije" page links to (monthly picks, brand actions, sale categories), in tabs with their name and id. Without tab, it reads the first one. Each product has its code, link, name, price in euros, the struck price of a clearance, the Klub member price with its conditions and end date, the earlier reference price and pictures. 36 products a page; has_next_page says when to stop. A tab with no product returns an empty deals list.

- Site: emmezeta.hr
- Address: `reduck/emmezeta.hr/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emmezeta.hr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs in a previous result. Default: the first one.
- `page` (integer, optional): Page of products, 36 a page.

## Output

- `tab` (object, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Emmezeta deals" do?

List the products of a deals page of the Emmezeta (emmezeta.hr) webshop, and the deals pages its "Akcije i promocije" page links to (monthly picks, brand actions, sale categories), in tabs with their name and id. Without tab, it reads the first one. Each product has its code, link, name, price in euros, the struck price of a clearance, the Klub member price with its conditions and end date, the earlier reference price and pictures. 36 products a page; has_next_page says when to stop. A tab with no product returns an empty deals list.

### How do I automatically list Emmezeta deals on emmezeta.hr?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/list_deals

### Is there a emmezeta.hr API to list Emmezeta deals?

You do not need one. "List Emmezeta deals" drives the real emmezeta.hr pages in a browser, so it works whether or not emmezeta.hr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, total_count, has_next_page.

### Do I need to be logged in to emmezeta.hr?

No. It only uses pages of emmezeta.hr that are reachable without signing in.

### Does it change anything on emmezeta.hr, or only read data?

It only reads. It looks things up on emmezeta.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emmezeta.hr/list_deals
