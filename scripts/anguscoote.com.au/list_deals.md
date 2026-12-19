# List Angus & Coote deals

Automatically list Angus & Coote deals on anguscoote.com.au. List the products on sale at Angus & Coote (anguscoote.com.au, Australia), 24 a page, from its Sale page or one of its sections (earrings, rings, watches, gold, diamonds…) by the id from tabs. Each deal gives its id, URL, name, sale price and regular price with their labels as the site writes them ("Now", "Reg."), currency, pictures, badge and sizes. Returns the sections of the sale in tabs, the total count, whether a next page exists, and the sort orders and filters the page offers. An empty list means the section has no product on sale today. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: anguscoote.com.au
- Address: `reduck/anguscoote.com.au/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anguscoote.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs (for example category/earrings or shop-by/diamonds). Omit for the whole Sale page.
- `page` (integer, optional): Page, 24 deals each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), newest, popular (best seller), price-asc, price-desc, sale.
- `filters` (array, optional): Filters as field:value, from filters of an earlier call, for example "filtercategory:Rings".

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `label` (string | null, optional)
- `filters` (array, optional)
- `sort_options` (array, optional)

## FAQ

### What does "List Angus & Coote deals" do?

List the products on sale at Angus & Coote (anguscoote.com.au, Australia), 24 a page, from its Sale page or one of its sections (earrings, rings, watches, gold, diamonds…) by the id from tabs. Each deal gives its id, URL, name, sale price and regular price with their labels as the site writes them ("Now", "Reg."), currency, pictures, badge and sizes. Returns the sections of the sale in tabs, the total count, whether a next page exists, and the sort orders and filters the page offers. An empty list means the section has no product on sale today. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Angus & Coote deals on anguscoote.com.au?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/list_deals

### Is there a anguscoote.com.au API to list Angus & Coote deals?

You do not need one. "List Angus & Coote deals" drives the real anguscoote.com.au pages in a browser, so it works whether or not anguscoote.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, label, filters, sort_options, has_next_page, total_results.

### Do I need to be logged in to anguscoote.com.au?

No. It only uses pages of anguscoote.com.au that are reachable without signing in.

### Does it change anything on anguscoote.com.au, or only read data?

It only reads. It looks things up on anguscoote.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anguscoote.com.au/list_deals
