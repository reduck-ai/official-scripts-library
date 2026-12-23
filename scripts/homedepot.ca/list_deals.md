# List Home Depot Canada deals

Automatically list Home Depot Canada deals on homedepot.ca. List the products homedepot.ca sells below their regular price, 40 a page: each product's SKU, name, brand, URL, picture, price, the price before the discount, the saving in dollars and percent, rating and review count, in CAD. Without a tab, it reads every product of the site's Savings filter. Returns the sections of the Specials & Offers menu (Bath Savings, Clearance and others) as tabs: pass the id of one as tab to read it. Pass has_next_page and page to read further pages.

- Site: homedepot.ca
- Address: `reduck/homedepot.ca/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/list_deals
```

## Input

- `tab` (string, optional): The id of a tab this script returned. Default: every product of the Savings filter.
- `page` (integer, optional): Result page, 40 products a page.
- `sort` (string, optional): relevance (Recommended, the default), price-asc, price-desc, reviewAvgRating (Highest Rated).

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Home Depot Canada deals" do?

List the products homedepot.ca sells below their regular price, 40 a page: each product's SKU, name, brand, URL, picture, price, the price before the discount, the saving in dollars and percent, rating and review count, in CAD. Without a tab, it reads every product of the site's Savings filter. Returns the sections of the Specials & Offers menu (Bath Savings, Clearance and others) as tabs: pass the id of one as tab to read it. Pass has_next_page and page to read further pages.

### How do I automatically list Home Depot Canada deals on homedepot.ca?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/list_deals

### Is there a homedepot.ca API to list Home Depot Canada deals?

You do not need one. "List Home Depot Canada deals" drives the real homedepot.ca pages in a browser, so it works whether or not homedepot.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to homedepot.ca?

No. It only uses pages of homedepot.ca that are reachable without signing in.

### Does it change anything on homedepot.ca, or only read data?

It only reads. It looks things up on homedepot.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.ca/list_deals
