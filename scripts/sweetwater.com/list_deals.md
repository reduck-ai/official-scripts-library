# List Sweetwater deals

Automatically list Sweetwater deals on sweetwater.com. List the products of Sweetwater's DealZone (sweetwater.com, US), 42 a page: each product's name, link, item id, price in US dollars, price before the discount, deal label ("$100.00 Off!"), rating, review count, picture, stock flag and open-box offers. Without tab it reads the Price Drops section; tabs lists every DealZone section (by category, open box, rebates and promos, bundles, used, B-stock), whose id you pass back as tab.

- Site: sweetwater.com
- Address: `reduck/sweetwater.com/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sweetwater.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/list_deals
```

## Input

- `tab` (string, optional): A DealZone section id from tabs, e.g. price-drops, guitar-deals, demos, rebates-and-promos.
- `page` (integer, optional): Result page, 42 products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Sweetwater deals" do?

List the products of Sweetwater's DealZone (sweetwater.com, US), 42 a page: each product's name, link, item id, price in US dollars, price before the discount, deal label ("$100.00 Off!"), rating, review count, picture, stock flag and open-box offers. Without tab it reads the Price Drops section; tabs lists every DealZone section (by category, open box, rebates and promos, bundles, used, B-stock), whose id you pass back as tab.

### How do I automatically list Sweetwater deals on sweetwater.com?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/list_deals

### Is there a sweetwater.com API to list Sweetwater deals?

You do not need one. "List Sweetwater deals" drives the real sweetwater.com pages in a browser, so it works whether or not sweetwater.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to sweetwater.com?

No. It only uses pages of sweetwater.com that are reachable without signing in.

### Does it change anything on sweetwater.com, or only read data?

It only reads. It looks things up on sweetwater.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sweetwater.com/list_deals
