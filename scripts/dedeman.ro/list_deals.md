# List Dedeman deals

Automatically list Dedeman deals on dedeman.ro. The products dedeman.ro, the Romanian DIY and home store, sells below their regular price ("Super Preț"), category by category: a category's products in the site's own "special offers" order, kept to those that show a price before the discount. Without a tab it reads the first category of the site's menu and lists every category of the menu as tabs (its id, name and parent); pass a tab id to read that category, with pages of 72. Each deal has its code, URL, name, price and price before the discount in RON, the price label, unit, picture, rating, review count, badges and availability lines.

- Site: dedeman.ro
- Address: `reduck/dedeman.ro/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dedeman.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/list_deals
```

## Input

- `tab` (string, optional): The id of a category, from `tabs` (for example "scule-electrice/c/39"). Omit it to read the first category of the site's menu and get the list of tabs.
- `page` (integer, optional): Page of the category, 72 products a page. has_next_page says when to stop.

## Output

- `tab` (string, required): The id of the category read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): Every category of the site's menu, in its order, when the run had no tab; empty when a tab was given.
- `deals` (array, required)
- `currency` (string, required): RON for every price (the site writes lei).
- `tab_name` (string | null, required): The category's title, as the page writes it.
- `has_next_page` (boolean, required): True when every product of this page is reduced and the category has more pages: the next page may hold more deals.
- `total_results` (integer | null, required): The count of products (reduced or not) the category's title states.

## FAQ

### What does "List Dedeman deals" do?

The products dedeman.ro, the Romanian DIY and home store, sells below their regular price ("Super Preț"), category by category: a category's products in the site's own "special offers" order, kept to those that show a price before the discount. Without a tab it reads the first category of the site's menu and lists every category of the menu as tabs (its id, name and parent); pass a tab id to read that category, with pages of 72. Each deal has its code, URL, name, price and price before the discount in RON, the price label, unit, picture, rating, review count, badges and availability lines.

### How do I automatically list Dedeman deals on dedeman.ro?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/list_deals

### Is there a dedeman.ro API to list Dedeman deals?

You do not need one. "List Dedeman deals" drives the real dedeman.ro pages in a browser, so it works whether or not dedeman.ro offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, tab_name, has_next_page, total_results.

### Do I need to be logged in to dedeman.ro?

No. It only uses pages of dedeman.ro that are reachable without signing in.

### Does it change anything on dedeman.ro, or only read data?

It only reads. It looks things up on dedeman.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dedeman.ro/list_deals
