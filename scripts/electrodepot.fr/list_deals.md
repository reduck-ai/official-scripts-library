# List Electro Dépôt deals

Automatically list Electro Dépôt deals on electrodepot.fr. List the products that the Electro Dépôt French store (electrodepot.fr) sells below their former price, one listing page at a time. The site has no deals page and no filter of reduced products: its reduced products are spread over its categories, so each call reads one page of one place of its menu (a category, or a highlighted entry such as the Christmas selection) and returns the products of that page whose card shows a struck-through price. For each: product id, reference, name, link, brand, price and list price in euros, the reduction label (for example Prix en baisse), badge, images, rating, review count, condition, and the availability and delivery lines of the card. Returns the places of the menu in tabs: pass one id as tab, and page through it until has_next_page is false, then go on with the next tab. Without tab it reads the first category of the menu. A page without a reduced product returns an empty list. The store in the availability lines is the one the site picks from where the browser connects.

- Site: electrodepot.fr
- Address: `reduck/electrodepot.fr/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electrodepot.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/list_deals
```

## Input

- `tab` (string, optional): A place of the site, by its id from tabs (for example tv-image-son/television or noel-les-prix-cadeaux). Omit for the first category of the menu, gros-electromenager/lave-linge.
- `page` (integer, optional): Page of the place. Stop when has_next_page is false.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required): Whether this place has a next page. When false, go on with the next tab of tabs.

## FAQ

### What does "List Electro Dépôt deals" do?

List the products that the Electro Dépôt French store (electrodepot.fr) sells below their former price, one listing page at a time. The site has no deals page and no filter of reduced products: its reduced products are spread over its categories, so each call reads one page of one place of its menu (a category, or a highlighted entry such as the Christmas selection) and returns the products of that page whose card shows a struck-through price. For each: product id, reference, name, link, brand, price and list price in euros, the reduction label (for example Prix en baisse), badge, images, rating, review count, condition, and the availability and delivery lines of the card. Returns the places of the menu in tabs: pass one id as tab, and page through it until has_next_page is false, then go on with the next tab. Without tab it reads the first category of the menu. A page without a reduced product returns an empty list. The store in the availability lines is the one the site picks from where the browser connects.

### How do I automatically list Electro Dépôt deals on electrodepot.fr?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/list_deals

### Is there a electrodepot.fr API to list Electro Dépôt deals?

You do not need one. "List Electro Dépôt deals" drives the real electrodepot.fr pages in a browser, so it works whether or not electrodepot.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to electrodepot.fr?

No. It only uses pages of electrodepot.fr that are reachable without signing in.

### Does it change anything on electrodepot.fr, or only read data?

It only reads. It looks things up on electrodepot.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electrodepot.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electrodepot.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electrodepot.fr/list_deals
