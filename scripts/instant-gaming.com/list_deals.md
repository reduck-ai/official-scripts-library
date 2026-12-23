# List Instant Gaming deals

Automatically list Instant Gaming deals on instant-gaming.com. List the products on Instant Gaming's German Daily Deals page, the store's 24-hour offers: each deal's id, url, name, deal price in euros, discount badge and picture. Returns tabs, the deals places of the site with their id: daily-deals (the default) and discount, the store's search sorted by highest discount, which pass a page number to read further. An empty deals list means the page shows no deal now.

- Site: instant-gaming.com
- Address: `reduck/instant-gaming.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/instant-gaming.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/list_deals
```

## Input

- `tab` (string, optional): An id from tabs: daily-deals is the Daily Deals page, discount the store's search sorted by highest discount.
- `page` (integer, optional): Page of the discount tab. The Daily Deals page has one page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Instant Gaming deals" do?

List the products on Instant Gaming's German Daily Deals page, the store's 24-hour offers: each deal's id, url, name, deal price in euros, discount badge and picture. Returns tabs, the deals places of the site with their id: daily-deals (the default) and discount, the store's search sorted by highest discount, which pass a page number to read further. An empty deals list means the page shows no deal now.

### How do I automatically list Instant Gaming deals on instant-gaming.com?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/list_deals

### Is there a instant-gaming.com API to list Instant Gaming deals?

You do not need one. "List Instant Gaming deals" drives the real instant-gaming.com pages in a browser, so it works whether or not instant-gaming.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, currency, has_next_page.

### Do I need to be logged in to instant-gaming.com?

No. It only uses pages of instant-gaming.com that are reachable without signing in.

### Does it change anything on instant-gaming.com, or only read data?

It only reads. It looks things up on instant-gaming.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/instant-gaming.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/instant-gaming.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/instant-gaming.com/list_deals
