# List Sears deals

Automatically list Sears deals on sears.com. List the deals on Sears's Hot Deals page, 50 per page, in the page's Recommended order: each deal's title, brand, department and category, link, picture, the sale price as the page writes it (a price, or an offer such as "Up to 30% Off Select Appliances") with the price as a number when it is one, the regular price and savings when shown, the flag (for example SALE), the deal type, stock, free shipping, rating and review count, seller and the end time of a timed deal. Returns the number of deals the page states, whether a next page exists (pass page to continue), the deals pages the site links to (Hot Deals, Rebates) and the facets the page offers with their counts (event, department, category, brand).

- Site: sears.com
- Address: `reduck/sears.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sears.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sears.com/list_deals
```

## Input

- `page` (integer, optional): Page of 50 deals, from 1. Continue while has_more is true.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages the site links to from this page.
- `deals` (array, required)
- `facets` (array, required): The filters the page offers, with the number of deals of each value.
- `has_more` (boolean, required)
- `total_results` (integer, required): Number of deals the page states.

## FAQ

### What does "List Sears deals" do?

List the deals on Sears's Hot Deals page, 50 per page, in the page's Recommended order: each deal's title, brand, department and category, link, picture, the sale price as the page writes it (a price, or an offer such as "Up to 30% Off Select Appliances") with the price as a number when it is one, the regular price and savings when shown, the flag (for example SALE), the deal type, stock, free shipping, rating and review count, seller and the end time of a timed deal. Returns the number of deals the page states, whether a next page exists (pass page to continue), the deals pages the site links to (Hot Deals, Rebates) and the facets the page offers with their counts (event, department, category, brand).

### How do I automatically list Sears deals on sears.com?

Ask an AI agent connected to Reduck to run reduck/sears.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/list_deals

### Is there a sears.com API to list Sears deals?

You do not need one. "List Sears deals" drives the real sears.com pages in a browser, so it works whether or not sears.com offers an API for this.

### What information do I need to provide?

Optional: page.

### What does it return?

It returns url, page, tabs, deals, facets, has_more, total_results.

### Do I need to be logged in to sears.com?

No. It only uses pages of sears.com that are reachable without signing in.

### Does it change anything on sears.com, or only read data?

It only reads. It looks things up on sears.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sears.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sears.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sears.com/list_deals
