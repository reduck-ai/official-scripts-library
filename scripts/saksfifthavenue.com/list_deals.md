# List Saks Fifth Avenue deals

Automatically list Saks Fifth Avenue deals on saksfifthavenue.com. List the reduced products of saksfifthavenue.com's Sale section (the US store, prices in US dollars), one page at a time, with the sort orders the site offers. Each deal gives its URL and id (which Get Saks Fifth Avenue product takes), brand, name, sale price, price before the discount, pictures, the card's badge and its promotion line. Without a tab it reads the whole Sale page; pass a tab id from tabs (Women's Clothing, Men, Shoes, Handbags…) to read that category's sale only. Returns the count of products the page states; an empty list when the page has none.

- Site: saksfifthavenue.com
- Address: `reduck/saksfifthavenue.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/saksfifthavenue.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the Sale section, by its id from tabs (for example women-s-apparel/sale). Omit for the whole Sale page.
- `page` (integer, optional)
- `sort` (string, optional): featured_newest (Featured, the default), best-sellers-dollars, newest, price-high-to-low, price-low-to-high, sale-first, brand (Brand A-Z).
- `limit` (integer, optional): Products per page; the site's own page holds 24.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total_results` (integer | null, required)
- `currency` (string | null, optional)
- `has_more` (boolean, optional)

## FAQ

### What does "List Saks Fifth Avenue deals" do?

List the reduced products of saksfifthavenue.com's Sale section (the US store, prices in US dollars), one page at a time, with the sort orders the site offers. Each deal gives its URL and id (which Get Saks Fifth Avenue product takes), brand, name, sale price, price before the discount, pictures, the card's badge and its promotion line. Without a tab it reads the whole Sale page; pass a tab id from tabs (Women's Clothing, Men, Shoes, Handbags…) to read that category's sale only. Returns the count of products the page states; an empty list when the page has none.

### How do I automatically list Saks Fifth Avenue deals on saksfifthavenue.com?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/list_deals

### Is there a saksfifthavenue.com API to list Saks Fifth Avenue deals?

You do not need one. "List Saks Fifth Avenue deals" drives the real saksfifthavenue.com pages in a browser, so it works whether or not saksfifthavenue.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_more, total_results.

### Do I need to be logged in to saksfifthavenue.com?

No. It only uses pages of saksfifthavenue.com that are reachable without signing in.

### Does it change anything on saksfifthavenue.com, or only read data?

It only reads. It looks things up on saksfifthavenue.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/saksfifthavenue.com/list_deals
