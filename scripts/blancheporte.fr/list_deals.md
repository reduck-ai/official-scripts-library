# List Blancheporte deals

Automatically list Blancheporte deals on blancheporte.fr. List the products of Blancheporte's deals pages (blancheporte.fr, "Bons plans"): its outlet by default, or another deals page by its id from tabs (outlet for women, men, lingerie, home or shoes, small prices, cheapest prices). Returns 30 products a call: each one's id, URL, name, price in euros, badge ("Outlet"), pictures, colours, sizes with those sold out, and rating, with the total, the deals pages and the filters of the page. Pass next_cursor back as cursor for the next products; it is null at the end. Outside the French sales periods, Blancheporte shows no price before the discount on its outlet, so list_price is then null.

- Site: blancheporte.fr
- Address: `reduck/blancheporte.fr/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blancheporte.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default: the whole outlet.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Maximum price, in euros.
- `minPrice` (number, optional): Minimum price, in euros.
- `refinements` (array, optional): Filters as group:value, taken from filters of an earlier call, for example bp_tailleFemme:48 (size) or bp_colorRefinement:bleu (colour). Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages the site links to now.
- `deals` (array, required)
- `total` (integer | null, required)
- `filters` (array, required): The filters the page offers, each option with the value that refinements takes.
- `heading` (string, required)
- `next_cursor` (integer | null, required): Null on the last page.

## FAQ

### What does "List Blancheporte deals" do?

List the products of Blancheporte's deals pages (blancheporte.fr, "Bons plans"): its outlet by default, or another deals page by its id from tabs (outlet for women, men, lingerie, home or shoes, small prices, cheapest prices). Returns 30 products a call: each one's id, URL, name, price in euros, badge ("Outlet"), pictures, colours, sizes with those sold out, and rating, with the total, the deals pages and the filters of the page. Pass next_cursor back as cursor for the next products; it is null at the end. Outside the French sales periods, Blancheporte shows no price before the discount on its outlet, so list_price is then null.

### How do I automatically list Blancheporte deals on blancheporte.fr?

Ask an AI agent connected to Reduck to run reduck/blancheporte.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/list_deals

### Is there a blancheporte.fr API to list Blancheporte deals?

You do not need one. "List Blancheporte deals" drives the real blancheporte.fr pages in a browser, so it works whether or not blancheporte.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, tabs, deals, total, filters, heading, next_cursor.

### Do I need to be logged in to blancheporte.fr?

No. It only uses pages of blancheporte.fr that are reachable without signing in.

### Does it change anything on blancheporte.fr, or only read data?

It only reads. It looks things up on blancheporte.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blancheporte.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blancheporte.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blancheporte.fr/list_deals
