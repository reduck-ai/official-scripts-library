# List Brico Cash deals

Automatically list Brico Cash deals on bricocash.fr. List the reduced products of Brico Cash France (bricocash.fr), up to 48 at a time, each with its price and its struck-through price in euros, discount, coupon, picture, stock line, delivery and pickup lines, seller, rating and review count. By default, it reads the site's own discount filter over the whole shop. tabs lists the special pages that the site's home page links to now, beside its departments (such as Déstockage, Arrivages or Nos prix bas), each with its id: pass one as tab to read the reduced products of that page only. Some of these pages, Déstockage above all, show their discounts for a chosen store only: give zipCode, a French postcode, to read them for the first store that the site's store picker lists for it, which ships_to names; without it, such a page often returns an empty list. min_discount keeps the products reduced by at least this percentage. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

- Site: bricocash.fr
- Address: `reduck/bricocash.fr/list_deals`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bricocash.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a page from tabs, such as op-destockage. Leave out for the reduced products of the whole shop.
- `sort` (string, optional): Lowest price first, highest price first, or best rated first. Leave out for the site's order.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `zipCode` (string, optional): A postcode of France, such as 01000: gives the discounts and the stock of the first store that the site's store picker lists for it.
- `min_discount` (integer, optional): The minimum discount, in percent: the steps of the site's discount filter.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): The number of reduced products the site counts in this place.
- `next_cursor` (integer | null, required)
- `ships_to` (string | null, optional): The store chosen for zipCode. Null when none is chosen.

## FAQ

### What does "List Brico Cash deals" do?

List the reduced products of Brico Cash France (bricocash.fr), up to 48 at a time, each with its price and its struck-through price in euros, discount, coupon, picture, stock line, delivery and pickup lines, seller, rating and review count. By default, it reads the site's own discount filter over the whole shop. tabs lists the special pages that the site's home page links to now, beside its departments (such as Déstockage, Arrivages or Nos prix bas), each with its id: pass one as tab to read the reduced products of that page only. Some of these pages, Déstockage above all, show their discounts for a chosen store only: give zipCode, a French postcode, to read them for the first store that the site's store picker lists for it, which ships_to names; without it, such a page often returns an empty list. min_discount keeps the products reduced by at least this percentage. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

### How do I automatically list Brico Cash deals on bricocash.fr?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/list_deals

### Is there a bricocash.fr API to list Brico Cash deals?

You do not need one. "List Brico Cash deals" drives the real bricocash.fr pages in a browser, so it works whether or not bricocash.fr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, zipCode, min_discount.

### What does it return?

It returns tab, url, tabs, deals, total, ships_to, next_cursor.

### Do I need to be logged in to bricocash.fr?

No. It only uses pages of bricocash.fr that are reachable without signing in.

### Does it change anything on bricocash.fr, or only read data?

It only reads. It looks things up on bricocash.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bricocash.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bricocash.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bricocash.fr/list_deals
