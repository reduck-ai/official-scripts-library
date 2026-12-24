# List La Poste shop deals

Automatically list La Poste shop deals on laposte.fr. List the products the laposte.fr shop sells below their regular price, as its listing with the Promotions filter shows them: name, URL and id, price and the price before the discount with the discount badge, brand, badges and picture, in euros, with the count the page states. Without a tab, the whole shop; with a tab (an id from tabs, a category of the shop), that category only. tabs lists the categories the page offers. An empty list when the category has no reduced product. When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: laposte.fr
- Address: `reduck/laposte.fr/list_deals`
- Updated: 2026-12-21 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/laposte.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/laposte.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a place to read, from tabs: a category of the shop. boutique, the default, is the whole shop.
- `limit` (integer, optional): The most products to return, from the first page (96 at most).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_results` (integer | null, required)
- `tab_name` (string | null, optional)

## FAQ

### What does "List La Poste shop deals" do?

List the products the laposte.fr shop sells below their regular price, as its listing with the Promotions filter shows them: name, URL and id, price and the price before the discount with the discount badge, brand, badges and picture, in euros, with the count the page states. Without a tab, the whole shop; with a tab (an id from tabs, a category of the shop), that category only. tabs lists the categories the page offers. An empty list when the category has no reduced product. When laposte.fr refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list La Poste shop deals on laposte.fr?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/list_deals

### Is there a laposte.fr API to list La Poste shop deals?

You do not need one. "List La Poste shop deals" drives the real laposte.fr pages in a browser, so it works whether or not laposte.fr offers an API for this.

### What information do I need to provide?

Optional: tab, limit.

### What does it return?

It returns tab, url, tabs, deals, currency, tab_name, total_results.

### Do I need to be logged in to laposte.fr?

No. It only uses pages of laposte.fr that are reachable without signing in.

### Does it change anything on laposte.fr, or only read data?

It only reads. It looks things up on laposte.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/laposte.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laposte.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/laposte.fr/list_deals
