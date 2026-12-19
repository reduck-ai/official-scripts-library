# List ASDA Groceries Rollback deals

Automatically list ASDA Groceries Rollback deals on asda.com. List the products on Rollback at ASDA Groceries (asda.com/groceries/rollback), ASDA's page of products sold below their earlier price, one page of up to 63 at a time: each product's id, URL, name, brand, Rollback price and the price before it, price per unit, offer badge, label (for example "New"), size, picture, rating, review count and stock. Returns in tabs the Rollback sections that list products (View All, and seasonal ones such as "1000 Rollbacks"): pass a tab's id back as tab to read that section only. Without tab, it reads View All. When the section holds no product, deals is empty. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: asda.com
- Address: `reduck/asda.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asda.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asda.com/list_deals
```

## Input

- `tab` (string, optional): A Rollback section, by its id from tabs (for example food-drink). Omit for View All.
- `page` (integer, optional): Result page, from 1. total_pages says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_pages` (integer, required)
- `total_results` (integer, required)

## FAQ

### What does "List ASDA Groceries Rollback deals" do?

List the products on Rollback at ASDA Groceries (asda.com/groceries/rollback), ASDA's page of products sold below their earlier price, one page of up to 63 at a time: each product's id, URL, name, brand, Rollback price and the price before it, price per unit, offer badge, label (for example "New"), size, picture, rating, review count and stock. Returns in tabs the Rollback sections that list products (View All, and seasonal ones such as "1000 Rollbacks"): pass a tab's id back as tab to read that section only. Without tab, it reads View All. When the section holds no product, deals is empty. When ASDA refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list ASDA Groceries Rollback deals on asda.com?

Ask an AI agent connected to Reduck to run reduck/asda.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/list_deals

### Is there a asda.com API to list ASDA Groceries Rollback deals?

You do not need one. "List ASDA Groceries Rollback deals" drives the real asda.com pages in a browser, so it works whether or not asda.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_pages, total_results.

### Do I need to be logged in to asda.com?

No. It only uses pages of asda.com that are reachable without signing in.

### Does it change anything on asda.com, or only read data?

It only reads. It looks things up on asda.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asda.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asda.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asda.com/list_deals
