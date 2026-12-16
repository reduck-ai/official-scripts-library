# List JCPenney deals

Automatically list JCPenney deals on jcpenney.com. List the products of jcpenney.com's Sale page, 48 at a time: each deal's id, name, URL, brand, price as the card shows it first (the price with code when a coupon applies), the highest price of its range, the price before the discount, the price type, the coupon code, the deal label ("HOLIDAY HOT DEALS!", "FLASH SALE!"), badges, rating, review count, colours and pictures. tabs lists the deal kinds the page offers (Sale, Clearance, Flash Sale, Buy 1 Get 1…) with their product count; pass a tab's id as tab to read that kind only. Without tab it reads Sale. Pass page for the next 48; has_next_page says when to stop. Prices are in US dollars. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: jcpenney.com
- Address: `reduck/jcpenney.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jcpenney.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/list_deals
```

## Input

- `tab` (string, optional): A deal kind by its id from tabs, for example CLEARANCE or FLASH SALE!. Default SALE.
- `page` (integer, optional): Result page, 48 deals a page.
- `sort` (string, optional): Sort order: relevance (Best Match), NA (New Arrivals), BS (Best Sellers), RHL (Ratings High - Low), LPHL (Price High - Low), LPLH (Price Low - High).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): As the site counts them; the site caps it at 10000.

## FAQ

### What does "List JCPenney deals" do?

List the products of jcpenney.com's Sale page, 48 at a time: each deal's id, name, URL, brand, price as the card shows it first (the price with code when a coupon applies), the highest price of its range, the price before the discount, the price type, the coupon code, the deal label ("HOLIDAY HOT DEALS!", "FLASH SALE!"), badges, rating, review count, colours and pictures. tabs lists the deal kinds the page offers (Sale, Clearance, Flash Sale, Buy 1 Get 1…) with their product count; pass a tab's id as tab to read that kind only. Without tab it reads Sale. Pass page for the next 48; has_next_page says when to stop. Prices are in US dollars. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list JCPenney deals on jcpenney.com?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/list_deals

### Is there a jcpenney.com API to list JCPenney deals?

You do not need one. "List JCPenney deals" drives the real jcpenney.com pages in a browser, so it works whether or not jcpenney.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to jcpenney.com?

No. It only uses pages of jcpenney.com that are reachable without signing in.

### Does it change anything on jcpenney.com, or only read data?

It only reads. It looks things up on jcpenney.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jcpenney.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jcpenney.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jcpenney.com/list_deals
