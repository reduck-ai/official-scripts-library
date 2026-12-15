# List Mattress Firm deals

Automatically list Mattress Firm deals on mattressfirm.com. List the products of mattressfirm.com's Sale & Clearance page, or of one of its deal tabs (for example Free Adjustable Base or 72 Hour Sale): each with its url, ids, name, brand, sale price and the price before the discount in USD when the page shows one, picture, delivery line, rating, review count, badges and promotion line. Returns the tabs found on the page (pass one id back as tab) and its other filters. Like the site's own list, page N holds every deal from the first up to page N (about 14 a page); has_next_page says when more remain. A tab with no deal today returns an empty list.

- Site: mattressfirm.com
- Address: `reduck/mattressfirm.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mattressfirm.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/list_deals
```

## Input

- `tab` (string, optional): A deal tab of the Sale & Clearance page, by its id from tabs. Omit for the whole page.
- `page` (integer, optional): How many pages of deals to load, as the site's list does.
- `filters` (object, optional): Other filters of the page, as facet name to value, from facets of an earlier call, e.g. {"size": "Queen"}.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `facets` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Mattress Firm deals" do?

List the products of mattressfirm.com's Sale & Clearance page, or of one of its deal tabs (for example Free Adjustable Base or 72 Hour Sale): each with its url, ids, name, brand, sale price and the price before the discount in USD when the page shows one, picture, delivery line, rating, review count, badges and promotion line. Returns the tabs found on the page (pass one id back as tab) and its other filters. Like the site's own list, page N holds every deal from the first up to page N (about 14 a page); has_next_page says when more remain. A tab with no deal today returns an empty list.

### How do I automatically list Mattress Firm deals on mattressfirm.com?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/list_deals

### Is there a mattressfirm.com API to list Mattress Firm deals?

You do not need one. "List Mattress Firm deals" drives the real mattressfirm.com pages in a browser, so it works whether or not mattressfirm.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, filters.

### What does it return?

It returns tab, url, page, tabs, deals, facets, currency, has_next_page, total_results.

### Do I need to be logged in to mattressfirm.com?

No. It only uses pages of mattressfirm.com that are reachable without signing in.

### Does it change anything on mattressfirm.com, or only read data?

It only reads. It looks things up on mattressfirm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mattressfirm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mattressfirm.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mattressfirm.com/list_deals
