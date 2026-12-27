# List Bergfreunde.nl deals

Automatically list Bergfreunde.nl deals on bergfreunde.nl. List the reduced products of bergfreunde.nl's Outlet (the Dutch shop), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("vanaf € 76,97" when variants differ), list_price (the struck-through price) and its label, discount_label ("tot -50%"), currency (EUR), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.nl product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. country sets the delivery country, the Netherlands (the default) or Belgium. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

- Site: bergfreunde.nl
- Address: `reduck/bergfreunde.nl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/list_deals
```

## Input

- `tab` (string, optional): A category of the Outlet, by its id from tabs. Omit for the whole Outlet.
- `sort` (string, optional): Sort order of the site: relevance (meest gekochte, the default), price_asc, price_desc, discount (highest discount), rating (top ratings), newest.
- `cursor` (integer, optional): Page number: next_cursor of the previous call; 1 for the first page.
- `country` (string, optional): Delivery country, as a code: NL (the Netherlands) or BE (Belgium). Default: the one the shop shows, the Netherlands.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bergfreunde.nl deals" do?

List the reduced products of bergfreunde.nl's Outlet (the Dutch shop), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("vanaf € 76,97" when variants differ), list_price (the struck-through price) and its label, discount_label ("tot -50%"), currency (EUR), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Bergfreunde.nl product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. country sets the delivery country, the Netherlands (the default) or Belgium. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

### How do I automatically list Bergfreunde.nl deals on bergfreunde.nl?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/list_deals

### Is there a bergfreunde.nl API to list Bergfreunde.nl deals?

You do not need one. "List Bergfreunde.nl deals" drives the real bergfreunde.nl pages in a browser, so it works whether or not bergfreunde.nl offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to bergfreunde.nl?

No. It only uses pages of bergfreunde.nl that are reachable without signing in.

### Does it change anything on bergfreunde.nl, or only read data?

It only reads. It looks things up on bergfreunde.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.nl/list_deals
