# List BUT.fr deals

Automatically list BUT.fr deals on but.fr. List the products on a BUT.fr deals page, 40 a page, in euros: by default "Toutes les promos" (Promos et bons plans). Each deal has its id, link, name, brand, price, struck-through list price and discount, the Ventes privees price when the card shows one (only a signed-in shopper pays it), badges, rating, review count, picture and seller. Returns the total, the page count and has_next_page, and tabs: the deals pages of the site's menu (Ventes privees, seasonal operations, Destockage) and the product families of the page. Pass a tab id as tab to read that place, and page to read further. Some products of a deals page show no struck-through price: their list_price is null. Pass the id or link to Get BUT product for delivery and stock. When BUT.fr refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: but.fr
- Address: `reduck/but.fr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/but.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/but.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example /themes/ventes-privees/index-c10537.html). Omit for Toutes les promos.
- `page` (integer, optional): Page of results, starting at 1. Stop when has_next_page is false.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the deals page.
- `currency` (string, required): The currency of every price: EUR.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List BUT.fr deals" do?

List the products on a BUT.fr deals page, 40 a page, in euros: by default "Toutes les promos" (Promos et bons plans). Each deal has its id, link, name, brand, price, struck-through list price and discount, the Ventes privees price when the card shows one (only a signed-in shopper pays it), badges, rating, review count, picture and seller. Returns the total, the page count and has_next_page, and tabs: the deals pages of the site's menu (Ventes privees, seasonal operations, Destockage) and the product families of the page. Pass a tab id as tab to read that place, and page to read further. Some products of a deals page show no struck-through price: their list_price is null. Pass the id or link to Get BUT product for delivery and stock. When BUT.fr refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list BUT.fr deals on but.fr?

Ask an AI agent connected to Reduck to run reduck/but.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/list_deals

### Is there a but.fr API to list BUT.fr deals?

You do not need one. "List BUT.fr deals" drives the real but.fr pages in a browser, so it works whether or not but.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to but.fr?

No. It only uses pages of but.fr that are reachable without signing in.

### Does it change anything on but.fr, or only read data?

It only reads. It looks things up on but.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/but.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/but.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/but.fr/list_deals
