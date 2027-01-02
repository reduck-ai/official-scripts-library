# List Alpinetrek.co.uk deals

Automatically list Alpinetrek.co.uk deals on alpinetrek.co.uk. List the reduced products of alpinetrek.co.uk's Outlet (the Bergfreunde outdoor shop for the United Kingdom), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("from £59.62" when variants differ), list_price (the struck-through price) and its label, discount_label ("up to 56%"), coupon, currency (GBP), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Alpinetrek.co.uk product gives them). coupon is the shop's voucher for opening a customer account, with its minimum order and terms. tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

- Site: alpinetrek.co.uk
- Address: `reduck/alpinetrek.co.uk/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpinetrek.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/list_deals
```

## Input

- `tab` (string, optional): A category of the Outlet, by its id from tabs (for example outdoor-shoes). Omit for the whole Outlet.
- `sort` (string, optional): Sort order of the site: relevance (Most popular, the default), price_asc, price_desc, discount (highest discount), rating (top ratings), newest.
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

### What does "List Alpinetrek.co.uk deals" do?

List the reduced products of alpinetrek.co.uk's Outlet (the Bergfreunde outdoor shop for the United Kingdom), 72 a page, with the site's sort orders. Each deal has id (article number), url, name, brand, title, category, price and its label ("from £59.62" when variants differ), list_price (the struck-through price) and its label, discount_label ("up to 56%"), coupon, currency (GBP), images, colors, rating, review_count and ships_to; availability, condition, shipping_price and delivery are null, as the cards show none of them (Get Alpinetrek.co.uk product gives them). coupon is the shop's voucher for opening a customer account, with its minimum order and terms. tabs lists the Outlet's categories (clothing, shoes, equipment, climbing, cycling, winter…) with their product counts: pass a tab's id back as tab to read that category only. Returns url, title, total_results and next_cursor (the next page number, null on the last page).

### How do I automatically list Alpinetrek.co.uk deals on alpinetrek.co.uk?

Ask an AI agent connected to Reduck to run reduck/alpinetrek.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/list_deals

### Is there a alpinetrek.co.uk API to list Alpinetrek.co.uk deals?

You do not need one. "List Alpinetrek.co.uk deals" drives the real alpinetrek.co.uk pages in a browser, so it works whether or not alpinetrek.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to alpinetrek.co.uk?

No. It only uses pages of alpinetrek.co.uk that are reachable without signing in.

### Does it change anything on alpinetrek.co.uk, or only read data?

It only reads. It looks things up on alpinetrek.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpinetrek.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinetrek.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpinetrek.co.uk/list_deals
