# List Bass Pro Shops Canada deals

Automatically list Bass Pro Shops Canada deals on basspro.ca. List the products of basspro.ca's Bargain Cave (its sale and clearance page, linked from the main menu), one page of 36, 72 or 108 at a time, with the site's sort orders. Each deal has its URL, id, name, brand, price in Canadian dollars (lowest of its variants, with the highest when the card shows a range), the price before the discount, its deal tags (Sale, Clearance), picture, rating and review count, and category. Also returns the deals page found in the site's menu as tabs (name and id); pass an id as tab to read that page. An empty list means the page has no product today.

- Site: basspro.ca
- Address: `reduck/basspro.ca/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/basspro.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/basspro.ca/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs. Default: the Bargain Cave of the main menu.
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

### What does "List Bass Pro Shops Canada deals" do?

List the products of basspro.ca's Bargain Cave (its sale and clearance page, linked from the main menu), one page of 36, 72 or 108 at a time, with the site's sort orders. Each deal has its URL, id, name, brand, price in Canadian dollars (lowest of its variants, with the highest when the card shows a range), the price before the discount, its deal tags (Sale, Clearance), picture, rating and review count, and category. Also returns the deals page found in the site's menu as tabs (name and id); pass an id as tab to read that page. An empty list means the page has no product today.

### How do I automatically list Bass Pro Shops Canada deals on basspro.ca?

Ask an AI agent connected to Reduck to run reduck/basspro.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.ca/list_deals

### Is there a basspro.ca API to list Bass Pro Shops Canada deals?

You do not need one. "List Bass Pro Shops Canada deals" drives the real basspro.ca pages in a browser, so it works whether or not basspro.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, per_page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to basspro.ca?

No. It only uses pages of basspro.ca that are reachable without signing in.

### Does it change anything on basspro.ca, or only read data?

It only reads. It looks things up on basspro.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/basspro.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/basspro.ca/list_deals
