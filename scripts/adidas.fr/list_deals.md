# List adidas.fr deals

Automatically list adidas.fr deals on adidas.fr. List the reduced products of the adidas French store (adidas.fr): its Outlet page, or another outlet page by its id from tabs (the pages of the Outlet menu, such as men's shoes or football) or from the tab of a filter value (gender, size, color, sport, discount and more). Returns one page of 48 deals, each with product_id, name, url, images, price, original price and the lowest price of the last 30 days in euros, rating, review count, badges and colors, plus the tabs, the filters with their values, counts and tabs, total_results, total_pages and has_next_page. Optional: the adidas sort orders. A page past the last one is refused with an error.

- Site: adidas.fr
- Address: `reduck/adidas.fr/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adidas.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adidas.fr/list_deals
```

## Input

- `tab` (string, optional): An outlet page, by its id from tabs, or a filter value's tab, of an earlier result (for example chaussures-hommes-outlet or football-outlet). Omit for the Outlet page.
- `page` (integer, optional): Result page, 48 deals each. total_pages in the result says how far adidas goes.
- `sort` (string, optional): Sort order: default (the adidas order), price_asc, price_desc, newest, top_sellers.

## Output

- `tab` (string, required): The id of the outlet page read.
- `url` (string, required)
- `tabs` (array, required): The pages of the adidas.fr Outlet menu. Pass an id as tab.
- `deals` (array, required)
- `filters` (array, required): The filters of the page. Each value gives the tab that applies it.
- `currency` (string, required): The currency of every price: EUR.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `page` (integer, optional)
- `sort` (string | null, optional): The sort adidas applied, as adidas names it; null for its default.
- `selected_filters` (array, optional)

## FAQ

### What does "List adidas.fr deals" do?

List the reduced products of the adidas French store (adidas.fr): its Outlet page, or another outlet page by its id from tabs (the pages of the Outlet menu, such as men's shoes or football) or from the tab of a filter value (gender, size, color, sport, discount and more). Returns one page of 48 deals, each with product_id, name, url, images, price, original price and the lowest price of the last 30 days in euros, rating, review count, badges and colors, plus the tabs, the filters with their values, counts and tabs, total_results, total_pages and has_next_page. Optional: the adidas sort orders. A page past the last one is refused with an error.

### How do I automatically list adidas.fr deals on adidas.fr?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/list_deals

### Is there a adidas.fr API to list adidas.fr deals?

You do not need one. "List adidas.fr deals" drives the real adidas.fr pages in a browser, so it works whether or not adidas.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, filters, currency, total_pages, has_next_page, total_results, selected_filters.

### Do I need to be logged in to adidas.fr?

No. It only uses pages of adidas.fr that are reachable without signing in.

### Does it change anything on adidas.fr, or only read data?

It only reads. It looks things up on adidas.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adidas.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adidas.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adidas.fr/list_deals
