# List Boot Barn deals

Automatically list Boot Barn deals on bootbarn.com. List the marked-down products of bootbarn.com (US), 24 at a time, from its Sale section: All Sale by default, or one of the sale and promotion pages of its Sale menu (men's sale boots, women's sale boots, kids' sale, holiday promotions…) by the id given in tabs. Each deal has its id, url, name, brand, price in US dollars, the original price and the savings label when the card shows them (for example "30% Total Savings"), its promotion line, the coupon to earn (for example "2 for $88"), badges and picture. Also returns the tabs found in the site's Sale menu, the total count of the page, its sort orders and filters. Promotion pages change with Boot Barn's events; a page that has no product returns an empty list. Pass page for the next 24.

- Site: bootbarn.com
- Address: `reduck/bootbarn.com/list_deals`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bootbarn.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/list_deals
```

## Input

- `tab` (string, optional): A tab id from tabs, e.g. sale/clearance/mens-clearance-boots. Default: All Sale.
- `page` (integer, optional)
- `sort` (string, optional): A sort id from sorts, e.g. price-low-to-high.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `sorts` (array, optional)
- `filters` (array, optional)
- `heading` (string | null, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Boot Barn deals" do?

List the marked-down products of bootbarn.com (US), 24 at a time, from its Sale section: All Sale by default, or one of the sale and promotion pages of its Sale menu (men's sale boots, women's sale boots, kids' sale, holiday promotions…) by the id given in tabs. Each deal has its id, url, name, brand, price in US dollars, the original price and the savings label when the card shows them (for example "30% Total Savings"), its promotion line, the coupon to earn (for example "2 for $88"), badges and picture. Also returns the tabs found in the site's Sale menu, the total count of the page, its sort orders and filters. Promotion pages change with Boot Barn's events; a page that has no product returns an empty list. Pass page for the next 24.

### How do I automatically list Boot Barn deals on bootbarn.com?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/list_deals

### Is there a bootbarn.com API to list Boot Barn deals?

You do not need one. "List Boot Barn deals" drives the real bootbarn.com pages in a browser, so it works whether or not bootbarn.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, filters, heading, currency, has_next_page, total_results.

### Do I need to be logged in to bootbarn.com?

No. It only uses pages of bootbarn.com that are reachable without signing in.

### Does it change anything on bootbarn.com, or only read data?

It only reads. It looks things up on bootbarn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bootbarn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bootbarn.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bootbarn.com/list_deals
