# List Bergfreunde.eu deals

Automatically list Bergfreunde.eu deals on bergfreunde.eu. List the reduced products of bergfreunde.eu's Outlet (the English shop for Europe), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("from € 48,38" when variants differ), list_price (the struck-through price) and its label, discount_label ("up to 56%"), currency (EUR), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.eu product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

- Site: bergfreunde.eu
- Address: `reduck/bergfreunde.eu/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.eu/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/list_deals
```

## Input

- `tab` (string, optional): A category of the Outlet, by its id from tabs (for example outdoor-shoes). Omit for the whole Outlet.
- `sort` (string, optional): Sort order of the site: relevance (Most popular, the default), price_asc, price_desc, discount (highest discount), rating (top ratings), newest.
- `cursor` (integer, optional): Page number: next_cursor of the previous call; 1 for the first page.
- `country` (string, optional): Delivery country, as a code. The shop delivers to these countries only. Default: the one the shop shows, Germany.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bergfreunde.eu deals" do?

List the reduced products of bergfreunde.eu's Outlet (the English shop for Europe), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("from € 48,38" when variants differ), list_price (the struck-through price) and its label, discount_label ("up to 56%"), currency (EUR), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.eu product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. country sets the delivery country, one of the 27 the shop delivers to; without it the shop shows Germany. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

### How do I automatically list Bergfreunde.eu deals on bergfreunde.eu?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/list_deals

### Is there a bergfreunde.eu API to list Bergfreunde.eu deals?

You do not need one. "List Bergfreunde.eu deals" drives the real bergfreunde.eu pages in a browser, so it works whether or not bergfreunde.eu offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to bergfreunde.eu?

No. It only uses pages of bergfreunde.eu that are reachable without signing in.

### Does it change anything on bergfreunde.eu, or only read data?

It only reads. It looks things up on bergfreunde.eu and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.eu/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.eu/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.eu/list_deals
