# List Alternate Netherlands deals

Automatically list Alternate Netherlands deals on alternate.nl. List the products Alternate Netherlands (alternate.nl) sells below their earlier price. Without a category, it reads the shop's day and week deals page (Dagaanbieding), which can be empty between two deals: deals is then an empty list. With a category (the path of an alternate.nl category page, such as /SSDs/Samsung-SSDs), it reads that category in the site's price advantage order and keeps the products that show a struck price. Each deal has its Alternate product id, name, brand, link, picture, price and struck price in euros (VAT included) with the site's hint for the struck price, badges, stock line, rating and review count. Pass page for the next page of a category. tabs lists the deals pages of the site.

- Site: alternate.nl
- Address: `reduck/alternate.nl/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alternate.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alternate.nl/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (dagaanbieding). Omit for the day and week deals page.
- `page` (integer, optional): The page of the category, from 1 (24 products a page).
- `category` (string, optional): The path of an alternate.nl category page, as its links and breadcrumbs give it (for example /SSDs/Samsung-SSDs). The run then reads that category in price advantage order instead of a deals page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): The number of products of the category, reduced or not.
- `category` (string | null, required)
- `currency` (string, required)

## FAQ

### What does "List Alternate Netherlands deals" do?

List the products Alternate Netherlands (alternate.nl) sells below their earlier price. Without a category, it reads the shop's day and week deals page (Dagaanbieding), which can be empty between two deals: deals is then an empty list. With a category (the path of an alternate.nl category page, such as /SSDs/Samsung-SSDs), it reads that category in the site's price advantage order and keeps the products that show a struck price. Each deal has its Alternate product id, name, brand, link, picture, price and struck price in euros (VAT included) with the site's hint for the struck price, badges, stock line, rating and review count. Pass page for the next page of a category. tabs lists the deals pages of the site.

### How do I automatically list Alternate Netherlands deals on alternate.nl?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/list_deals

### Is there a alternate.nl API to list Alternate Netherlands deals?

You do not need one. "List Alternate Netherlands deals" drives the real alternate.nl pages in a browser, so it works whether or not alternate.nl offers an API for this.

### What information do I need to provide?

Optional: tab, page, category.

### What does it return?

It returns tab, url, page, tabs, deals, total, category, currency.

### Do I need to be logged in to alternate.nl?

No. It only uses pages of alternate.nl that are reachable without signing in.

### Does it change anything on alternate.nl, or only read data?

It only reads. It looks things up on alternate.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alternate.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alternate.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alternate.nl/list_deals
