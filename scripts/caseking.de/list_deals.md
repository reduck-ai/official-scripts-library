# List Caseking deals

Automatically list Caseking deals on caseking.de. List the reduced products of caseking.de, the German PC hardware shop, from its SALE page, 40 a page. Returns deals (each with its id, name, url, price, list_price as the struck-through price, the discount badge such as "Spare 9%", availability, rating, review_count, images, brand) and tabs: the sections of the SALE page (Sale CPU, Sale Grafikkarten, the B-Ware sections...), each with its id and name. Pass a tab's id as tab to read only that section. Also returns total_results, has_next_page and url. When the sale holds no product, deals is empty. When Caseking refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: caseking.de
- Address: `reduck/caseking.de/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/caseking.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/caseking.de/list_deals
```

## Input

- `tab` (string, optional): The id of a section of the SALE page, from tabs (e.g. sale-cpu). Default: the whole SALE page.
- `page` (integer, optional): Result page, 40 products a page.
- `sort` (string, optional): Sort order, as on Caseking's own list. Default: the page's own order.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Caseking deals" do?

List the reduced products of caseking.de, the German PC hardware shop, from its SALE page, 40 a page. Returns deals (each with its id, name, url, price, list_price as the struck-through price, the discount badge such as "Spare 9%", availability, rating, review_count, images, brand) and tabs: the sections of the SALE page (Sale CPU, Sale Grafikkarten, the B-Ware sections...), each with its id and name. Pass a tab's id as tab to read only that section. Also returns total_results, has_next_page and url. When the sale holds no product, deals is empty. When Caseking refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Caseking deals on caseking.de?

Ask an AI agent connected to Reduck to run reduck/caseking.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/list_deals

### Is there a caseking.de API to list Caseking deals?

You do not need one. "List Caseking deals" drives the real caseking.de pages in a browser, so it works whether or not caseking.de offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to caseking.de?

No. It only uses pages of caseking.de that are reachable without signing in.

### Does it change anything on caseking.de, or only read data?

It only reads. It looks things up on caseking.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/caseking.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/caseking.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/caseking.de/list_deals
