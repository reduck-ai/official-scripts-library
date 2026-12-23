# List Interdiscount deals

Automatically list Interdiscount deals on interdiscount.ch. List the products of Interdiscount's (Switzerland) "Angebote" filter: the products on promotion across the whole shop ("Aktionen", the default tab) or every offer ("Alle"), 24 a page, optionally narrowed by a search text and sorted. Each deal has code, name, brand, url, price in CHF, list_price (the "statt" price) and savings when the shop shows a price before the discount, promotion labels, images, rating, review count and category. Returns the tabs the shop offers with their product counts, total_results and number_of_pages. A tab with no product today returns an empty list.

- Site: interdiscount.ch
- Address: `reduck/interdiscount.ch/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/interdiscount.ch/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/list_deals
```

## Input

- `tab` (string, optional): The id of a tab from tabs: Aktionen (products on promotion) or Alle (every offer).
- `page` (integer, optional)
- `sort` (string, optional)
- `query` (string, optional): Narrows the deals to a search, for example fernseher. Empty for the whole shop.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `total_results` (integer, optional)
- `number_of_pages` (integer, optional)

## FAQ

### What does "List Interdiscount deals" do?

List the products of Interdiscount's (Switzerland) "Angebote" filter: the products on promotion across the whole shop ("Aktionen", the default tab) or every offer ("Alle"), 24 a page, optionally narrowed by a search text and sorted. Each deal has code, name, brand, url, price in CHF, list_price (the "statt" price) and savings when the shop shows a price before the discount, promotion labels, images, rating, review count and category. Returns the tabs the shop offers with their product counts, total_results and number_of_pages. A tab with no product today returns an empty list.

### How do I automatically list Interdiscount deals on interdiscount.ch?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/list_deals

### Is there a interdiscount.ch API to list Interdiscount deals?

You do not need one. "List Interdiscount deals" drives the real interdiscount.ch pages in a browser, so it works whether or not interdiscount.ch offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, query.

### What does it return?

It returns tab, page, tabs, deals, currency, total_results, number_of_pages.

### Do I need to be logged in to interdiscount.ch?

No. It only uses pages of interdiscount.ch that are reachable without signing in.

### Does it change anything on interdiscount.ch, or only read data?

It only reads. It looks things up on interdiscount.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/interdiscount.ch/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/interdiscount.ch/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/interdiscount.ch/list_deals
