# List brack.ch sale products

Automatically list brack.ch sale products on brack.ch. List the products on sale at the Swiss shop brack.ch, one page of up to 48 at a time, from the sale products of one of its main departments (IT & Multimedia by default): each with its article number, link, name, brand, sale price and price before the discount in CHF, pictures, stock count, rating, review count and labels. Returns the departments as tabs: pass a tab's id to read that department. Pass next_page back as page; it is null on the last page. When brack.ch refuses the browser, the run fails with cause "blocked": run it on another browser.

- Site: brack.ch
- Address: `reduck/brack.ch/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brack.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brack.ch/list_deals
```

## Input

- `tab` (string, optional): A department by its id from tabs (for example haushalt-wohnen).
- `page` (integer, optional): The page, from 1; next_page of the previous call.
- `sort` (string, optional): The site's sort: rankasc (the default), priceasc, pricedesc, newdesc, stockdesc.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_page` (integer | null, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List brack.ch sale products" do?

List the products on sale at the Swiss shop brack.ch, one page of up to 48 at a time, from the sale products of one of its main departments (IT & Multimedia by default): each with its article number, link, name, brand, sale price and price before the discount in CHF, pictures, stock count, rating, review count and labels. Returns the departments as tabs: pass a tab's id to read that department. Pass next_page back as page; it is null on the last page. When brack.ch refuses the browser, the run fails with cause "blocked": run it on another browser.

### How do I automatically list brack.ch sale products on brack.ch?

Ask an AI agent connected to Reduck to run reduck/brack.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/list_deals

### Is there a brack.ch API to list brack.ch sale products?

You do not need one. "List brack.ch sale products" drives the real brack.ch pages in a browser, so it works whether or not brack.ch offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, next_page, total_results.

### Do I need to be logged in to brack.ch?

No. It only uses pages of brack.ch that are reachable without signing in.

### Does it change anything on brack.ch, or only read data?

It only reads. It looks things up on brack.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brack.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brack.ch/list_deals
