# List Dunelm deals

Automatically list Dunelm deals on dunelm.com. List the reduced products of dunelm.com (UK): by default its All Offers page, or one of the places of its Offers & Savings menu (clearance, a department's offers…) given by its id from tabs. One page of up to 60 products at a time, with Dunelm's sort and the filters of its left column. Each deal gives its id, link, name, price and the price before the discount (the lowest of its variants when they differ, with the range as the card writes it), currency GBP, the card's badge ("50% Off - Clearance"), pictures, rating and review count. The result also gives the tabs of the menu, the total count, the number of pages and the filters offered. A place with no reduced product returns an empty list.

- Site: dunelm.com
- Address: `reduck/dunelm.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dunelm.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dunelm.com/list_deals
```

## Input

- `tab` (string, optional): A place of the Offers & Savings menu, by its id from tabs of an earlier run. Omit for All Offers.
- `page` (integer, optional): Result page, 60 products a page. total_pages says when to stop.
- `sort` (string, optional): Sort order: relevance (Most Relevant, the default), newest, price_desc (Price: High - Low), price_asc (Price: Low - High).
- `filters` (array, optional): Filters as group:value, from filters of an earlier run on the same tab, e.g. "department:bedding" or "shop-by-discount:up-to-50-off".

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `tabs` (array, required): The places of the Offers & Savings menu.
- `deals` (array, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `total_results` (integer, required)
- `page` (integer, optional)

## FAQ

### What does "List Dunelm deals" do?

List the reduced products of dunelm.com (UK): by default its All Offers page, or one of the places of its Offers & Savings menu (clearance, a department's offers…) given by its id from tabs. One page of up to 60 products at a time, with Dunelm's sort and the filters of its left column. Each deal gives its id, link, name, price and the price before the discount (the lowest of its variants when they differ, with the range as the card writes it), currency GBP, the card's badge ("50% Off - Clearance"), pictures, rating and review count. The result also gives the tabs of the menu, the total count, the number of pages and the filters offered. A place with no reduced product returns an empty list.

### How do I automatically list Dunelm deals on dunelm.com?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/list_deals

### Is there a dunelm.com API to list Dunelm deals?

You do not need one. "List Dunelm deals" drives the real dunelm.com pages in a browser, so it works whether or not dunelm.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, total_pages, total_results.

### Do I need to be logged in to dunelm.com?

No. It only uses pages of dunelm.com that are reachable without signing in.

### Does it change anything on dunelm.com, or only read data?

It only reads. It looks things up on dunelm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dunelm.com/list_deals
