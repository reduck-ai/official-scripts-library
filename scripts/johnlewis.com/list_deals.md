# List John Lewis deals

Automatically list John Lewis deals on johnlewis.com. List the reduced products of the John Lewis UK store (johnlewis.com), one page of 72 at a time, from its Outlet by default or from a deals section given by its id from tabs. Each deal has its product number, link, name, brand, price and the earlier price struck through on its card (in pounds sterling), picture, rating, review count, colours with their sku ids and the offer labels the card shows (for example "Outlet", "Reduced To Clear"). Returns the sections the listing offers (the Outlet's offer types and categories) in tabs, the total count and whether a next page exists. A product of the Outlet without an earlier price is returned as the page lists it, with its earlier price null. A page past the last one returns an empty list; an unknown tab is refused.

- Site: johnlewis.com
- Address: `reduck/johnlewis.com/list_deals`
- Updated: 2026-12-21 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/johnlewis.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/list_deals
```

## Input

- `tab` (string, optional): A deals section, by its id from tabs of an earlier call (for example "outlet/reduced-to-clear/_/N-puqrZ1yzwd58"). Omit for the whole Outlet.
- `page` (integer, optional): Results page, 72 products per page. Stop when has_next_page is false.

## Output

- `tab` (string | null, required): The tab read; null for the whole Outlet.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals sections this listing offers: its offer types and its categories. Pass an id back as tab.
- `deals` (array, required)
- `title` (string | null, required): The heading of the listing, for example "Outlet".
- `currency` (string, required): GBP
- `page_count` (integer | null, required)
- `total_count` (integer | null, required): Number of products John Lewis states for the listing; null on a page past the end.
- `has_next_page` (boolean, required)

## FAQ

### What does "List John Lewis deals" do?

List the reduced products of the John Lewis UK store (johnlewis.com), one page of 72 at a time, from its Outlet by default or from a deals section given by its id from tabs. Each deal has its product number, link, name, brand, price and the earlier price struck through on its card (in pounds sterling), picture, rating, review count, colours with their sku ids and the offer labels the card shows (for example "Outlet", "Reduced To Clear"). Returns the sections the listing offers (the Outlet's offer types and categories) in tabs, the total count and whether a next page exists. A product of the Outlet without an earlier price is returned as the page lists it, with its earlier price null. A page past the last one returns an empty list; an unknown tab is refused.

### How do I automatically list John Lewis deals on johnlewis.com?

Ask an AI agent connected to Reduck to run reduck/johnlewis.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/list_deals

### Is there a johnlewis.com API to list John Lewis deals?

You do not need one. "List John Lewis deals" drives the real johnlewis.com pages in a browser, so it works whether or not johnlewis.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, page_count, total_count, has_next_page.

### Do I need to be logged in to johnlewis.com?

No. It only uses pages of johnlewis.com that are reachable without signing in.

### Does it change anything on johnlewis.com, or only read data?

It only reads. It looks things up on johnlewis.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/johnlewis.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/johnlewis.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/johnlewis.com/list_deals
