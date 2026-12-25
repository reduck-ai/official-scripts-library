# List Bergfreunde deals

Automatically list Bergfreunde deals on bergfreunde.de. List the reduced products of bergfreunde.de's Outlet (Germany), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("ab 6,30 €" when variants differ), list_price (the struck-through price) and its label, discount_label ("bis 25%"), currency (EUR), images, colors, rating and review_count; availability, condition, shipping_price, delivery and ships_to are null, as the cards show none of them (Get Bergfreunde product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, bike, winter…) with their product counts: pass a tab's id back as tab to read that category only. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

- Site: bergfreunde.de
- Address: `reduck/bergfreunde.de/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bergfreunde.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/list_deals
```

## Input

- `tab` (string, optional): A category of the Outlet, by its id from tabs (for example outdoor-schuhe). Omit for the whole Outlet.
- `sort` (string, optional): Sort order of the site: relevance (Beliebteste, the default), price_asc, price_desc, discount (highest discount), rating (best rated), newest.
- `cursor` (integer, optional): Page number: next_cursor of the previous call; 1 for the first page.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `title` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bergfreunde deals" do?

List the reduced products of bergfreunde.de's Outlet (Germany), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("ab 6,30 €" when variants differ), list_price (the struck-through price) and its label, discount_label ("bis 25%"), currency (EUR), images, colors, rating and review_count; availability, condition, shipping_price, delivery and ships_to are null, as the cards show none of them (Get Bergfreunde product gives them). tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, bike, winter…) with their product counts: pass a tab's id back as tab to read that category only. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

### How do I automatically list Bergfreunde deals on bergfreunde.de?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/list_deals

### Is there a bergfreunde.de API to list Bergfreunde deals?

You do not need one. "List Bergfreunde deals" drives the real bergfreunde.de pages in a browser, so it works whether or not bergfreunde.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to bergfreunde.de?

No. It only uses pages of bergfreunde.de that are reachable without signing in.

### Does it change anything on bergfreunde.de, or only read data?

It only reads. It looks things up on bergfreunde.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bergfreunde.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bergfreunde.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bergfreunde.de/list_deals
