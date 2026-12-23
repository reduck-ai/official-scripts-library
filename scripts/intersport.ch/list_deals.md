# List INTERSPORT Switzerland deals

Automatically list INTERSPORT Switzerland deals on intersport.ch. List the reduced products of the INTERSPORT Switzerland online shop (intersport.ch): its DEAL page (INTERSPORT Deals) by default, or its SALE page (all sale items) with tab "sale". Returns one page of results (about 48), with total_results, has_next_page, the tabs the menu offers (id, name, url) and deals, each with its name as the card writes it (brand · name), price, list_price (the struck-through price before the reduction, null when the card shows none), badges (such as -30%, SALE, PRICE HIT), picture, URL and id for Get INTERSPORT Switzerland product. Sort with the site's own orders. When the shop has no deal, deals is empty.

- Site: intersport.ch
- Address: `reduck/intersport.ch/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intersport.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intersport.ch/list_deals
```

## Input

- `tab` (string, optional): Which place to read: deals (the DEAL page, default) or sale (the SALE page). The ids come back in tabs.
- `page` (integer, optional)
- `sort` (string, optional): The site's sort orders; manual is the shop's own order.
- `language` (string, optional)

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List INTERSPORT Switzerland deals" do?

List the reduced products of the INTERSPORT Switzerland online shop (intersport.ch): its DEAL page (INTERSPORT Deals) by default, or its SALE page (all sale items) with tab "sale". Returns one page of results (about 48), with total_results, has_next_page, the tabs the menu offers (id, name, url) and deals, each with its name as the card writes it (brand · name), price, list_price (the struck-through price before the reduction, null when the card shows none), badges (such as -30%, SALE, PRICE HIT), picture, URL and id for Get INTERSPORT Switzerland product. Sort with the site's own orders. When the shop has no deal, deals is empty.

### How do I automatically list INTERSPORT Switzerland deals on intersport.ch?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/list_deals

### Is there a intersport.ch API to list INTERSPORT Switzerland deals?

You do not need one. "List INTERSPORT Switzerland deals" drives the real intersport.ch pages in a browser, so it works whether or not intersport.ch offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, language.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to intersport.ch?

No. It only uses pages of intersport.ch that are reachable without signing in.

### Does it change anything on intersport.ch, or only read data?

It only reads. It looks things up on intersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intersport.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intersport.ch/list_deals
