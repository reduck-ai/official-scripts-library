# List Brico Depot deals

Automatically list Brico Depot deals on bricodepot.fr. List the products that Brico Depot (bricodepot.fr) shows below their regular price in one place of its "Bons plans" menu (Opération, Premiers prix, Nouveautés…), one page of 24 products of that place at a time. Returns the places of the menu in tabs (pass an id back as tab; without it the first one is read), and for each reduced product its sku, name, link, price and struck-through regular price in euros, labels, picture, rating, review count, stock and delivery lines for the depot. Brico Depot sells at fixed depot prices and often has no reduced product: deals is then empty while scanned and total_results say how many products the page held. Prices, stock and the Opération listing depend on the depot: pass zipCode (a French postcode, set as the site's depot picker does) or depot_id. Without either, a place that the site lists only per depot fails with an error that says so. Stop paging when has_next_page is false.

- Site: bricodepot.fr
- Address: `reduck/bricodepot.fr/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricodepot.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricodepot.fr/list_deals
```

## Input

- `tab` (string, optional): A place of the Bons plans menu, by its id from tabs (for example operation or produits/premiers-prix). Omit for the first place of the menu.
- `page` (integer, optional): Page of the place's products, 24 per page. Stop when has_next_page is false.
- `zipCode` (string, optional): A French postcode: the depot that serves it gives the listing, prices, stock and delivery, as the site's depot picker sets it.
- `depot_id` (integer, optional): Depot whose listing, prices and stock to show, the depot_id returned by Search Brico Depot depots. Chooses the depot when zipCode is given too.

## Output

- `tab` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `scanned` (integer, required): How many products this page of the place held, reduced or not.
- `currency` (string, required)
- `depot_id` (integer | null, required)
- `ships_to` (string | null, required): The depot the listing, prices, stock and delivery are for.
- `total_pages` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Brico Depot deals" do?

List the products that Brico Depot (bricodepot.fr) shows below their regular price in one place of its "Bons plans" menu (Opération, Premiers prix, Nouveautés…), one page of 24 products of that place at a time. Returns the places of the menu in tabs (pass an id back as tab; without it the first one is read), and for each reduced product its sku, name, link, price and struck-through regular price in euros, labels, picture, rating, review count, stock and delivery lines for the depot. Brico Depot sells at fixed depot prices and often has no reduced product: deals is then empty while scanned and total_results say how many products the page held. Prices, stock and the Opération listing depend on the depot: pass zipCode (a French postcode, set as the site's depot picker does) or depot_id. Without either, a place that the site lists only per depot fails with an error that says so. Stop paging when has_next_page is false.

### How do I automatically list Brico Depot deals on bricodepot.fr?

Ask an AI agent connected to Reduck to run reduck/bricodepot.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.fr/list_deals

### Is there a bricodepot.fr API to list Brico Depot deals?

You do not need one. "List Brico Depot deals" drives the real bricodepot.fr pages in a browser, so it works whether or not bricodepot.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page, zipCode, depot_id.

### What does it return?

It returns tab, page, tabs, deals, scanned, currency, depot_id, ships_to, total_pages, has_next_page, total_results.

### Do I need to be logged in to bricodepot.fr?

No. It only uses pages of bricodepot.fr that are reachable without signing in.

### Does it change anything on bricodepot.fr, or only read data?

It only reads. It looks things up on bricodepot.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricodepot.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricodepot.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricodepot.fr/list_deals
