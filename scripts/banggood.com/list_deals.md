# List Banggood flash deals

Automatically list Banggood flash deals on banggood.com. List the deals on Banggood's Flash Deals page, 30 at a time: each product's id, name, URL, image, deal price and price before the deal (numbers and Banggood's labels), discount percent, currency, rating, units sold, ship-from warehouse, deal start and end time, and the New User Bonus and first-units flags. By default it reads the page's main deals grid; pass category (an id from categories) to keep one category, and next_cursor back as cursor for the next page (null after the last). Pass tab (an id from tabs) to read one product section of the page instead, such as a limited first-units offer. Returns the page's tabs and categories, which change with Banggood's events. Prices follow the store's currency for the browser (USD in the US).

- Site: banggood.com
- Address: `reduck/banggood.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_deals
```

## Input

- `tab` (string, optional): A product section of the Flash Deals page, by its id from tabs (e.g. floor3). Omit for the main deals grid.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first page. Not used with tab.
- `category` (string, optional): Keep one category of the main deals grid, by its id from categories. Not used with tab.

## Output

- `url` (string, required): The deals page read.
- `tabs` (array, required)
- `deals` (array, required)
- `categories` (array, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page; null when there is none.
- `tab` (string | null, optional): The section read, null for the main grid.
- `total` (integer | null, optional): Number of deals Banggood states for the main grid (with the category); null for a section.
- `category` (string | null, optional): The category kept, null for all.
- `tab_label` (string | null, optional): Title of the section read, as Banggood writes it.

## FAQ

### What does "List Banggood flash deals" do?

List the deals on Banggood's Flash Deals page, 30 at a time: each product's id, name, URL, image, deal price and price before the deal (numbers and Banggood's labels), discount percent, currency, rating, units sold, ship-from warehouse, deal start and end time, and the New User Bonus and first-units flags. By default it reads the page's main deals grid; pass category (an id from categories) to keep one category, and next_cursor back as cursor for the next page (null after the last). Pass tab (an id from tabs) to read one product section of the page instead, such as a limited first-units offer. Returns the page's tabs and categories, which change with Banggood's events. Prices follow the store's currency for the browser (USD in the US).

### How do I automatically list Banggood flash deals on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_deals

### Is there a banggood.com API to list Banggood flash deals?

You do not need one. "List Banggood flash deals" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, total, category, tab_label, categories, next_cursor.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/list_deals
