# List Bash deals

Automatically list Bash deals on bash.com. List the reduced products of bash.com's Sale (South Africa), one page at a time: name, brand, URL, price in rand, price before the discount, discount percentage, badges and picture. Optional: a tab (the Sale page of one department, by its id from tabs), a sort, filters as group:value from filters, and a page. Returns the tabs found in the site's menu, the filters the page offers, total and pages. An empty list means the sale page has no product now.

- Site: bash.com
- Address: `reduck/bash.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bash.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bash.com/list_deals
```

## Input

- `tab` (string, optional): A Sale page, by its id from tabs (for example women/sale or tech/sale). Omit for the whole Sale.
- `page` (integer, optional): Result page, 30 products a page. pages says how many there are.
- `sort` (string, optional): Sort order: OrderByReleaseDateDESC (newest, the page's default), OrderByPriceASC (lowest price) or OrderByPriceDESC (highest price).
- `filters` (array, optional): Filters as group:value from filters of an earlier call (for example Brand:Nike). Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `pages` (integer | null, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List Bash deals" do?

List the reduced products of bash.com's Sale (South Africa), one page at a time: name, brand, URL, price in rand, price before the discount, discount percentage, badges and picture. Optional: a tab (the Sale page of one department, by its id from tabs), a sort, filters as group:value from filters, and a page. Returns the tabs found in the site's menu, the filters the page offers, total and pages. An empty list means the sale page has no product now.

### How do I automatically list Bash deals on bash.com?

Ask an AI agent connected to Reduck to run reduck/bash.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/list_deals

### Is there a bash.com API to list Bash deals?

You do not need one. "List Bash deals" drives the real bash.com pages in a browser, so it works whether or not bash.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, pages, title, total, filters, currency.

### Do I need to be logged in to bash.com?

No. It only uses pages of bash.com that are reachable without signing in.

### Does it change anything on bash.com, or only read data?

It only reads. It looks things up on bash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bash.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bash.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bash.com/list_deals
