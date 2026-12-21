# List Cabela's deals

Automatically list Cabela's deals on cabelas.com. List the products of cabelas.com's Bargain Cave (its sale and clearance page, linked from the main menu), or of another sale page of the site, one page of 36, 72 or 108 at a time, with the site's sort orders. Each deal has its URL, id, name, brand, price (lowest of its variants, with the highest when the card shows a range), the price before the discount, currency (US dollars), picture, rating and review count, its offer labels (Clearance, Sale...) and category. Also returns the sale pages the site links (the menu's Bargain Cave, a seasonal sale banner) as tabs (name and id); pass an id as tab to read that page. An empty list means the page has no product today.

- Site: cabelas.com
- Address: `reduck/cabelas.com/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cabelas.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cabelas.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs. Default: the Bargain Cave.
- `page` (integer, optional)
- `sort` (string, optional)
- `per_page` (integer, optional)

## Output

- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `tabs` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Cabela's deals" do?

List the products of cabelas.com's Bargain Cave (its sale and clearance page, linked from the main menu), or of another sale page of the site, one page of 36, 72 or 108 at a time, with the site's sort orders. Each deal has its URL, id, name, brand, price (lowest of its variants, with the highest when the card shows a range), the price before the discount, currency (US dollars), picture, rating and review count, its offer labels (Clearance, Sale...) and category. Also returns the sale pages the site links (the menu's Bargain Cave, a seasonal sale banner) as tabs (name and id); pass an id as tab to read that page. An empty list means the page has no product today.

### How do I automatically list Cabela's deals on cabelas.com?

Ask an AI agent connected to Reduck to run reduck/cabelas.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cabelas.com/list_deals

### Is there a cabelas.com API to list Cabela's deals?

You do not need one. "List Cabela's deals" drives the real cabelas.com pages in a browser, so it works whether or not cabelas.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, per_page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to cabelas.com?

No. It only uses pages of cabelas.com that are reachable without signing in.

### Does it change anything on cabelas.com, or only read data?

It only reads. It looks things up on cabelas.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cabelas.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cabelas.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cabelas.com/list_deals
