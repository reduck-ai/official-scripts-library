# List Auchan deals

Automatically list Auchan deals on auchan.fr. List the products on promotion at the Auchan France store (auchan.fr), from its Promos page, one page of results at a time, in the order the site gives. Each deal has its id and reference (to pass to Get an Auchan product), name, brand, link, image, price in euros, the price before the discount and the discount sticker when the site shows them, the promotion flags (for example "2+1 offert", "10€ offerts*"), rating, review count, availability and delivery lines, and seller. Returns the department tabs of the Promos page: pass one tab id as tab to list that department's promotions only. Auchan shows grocery prices only for a chosen store: pass a postcode and the script chooses the nearest drive or Click & Collect store the site lists for it, as a guest. Without a postcode, grocery prices are null. A page past the end returns an empty list.

- Site: auchan.fr
- Address: `reduck/auchan.fr/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auchan.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auchan.fr/list_deals
```

## Input

- `tab` (string, optional): A department of the Promos page, by its id from tabs (for example "epicerie-salee/ca-n06"). Omit for all promotions.
- `page` (integer, optional): Results page, from 1.
- `postcode` (string, optional): French postcode (5 digits). When given, the script chooses the nearest drive or Click & Collect store Auchan lists for it, and the prices are that store's.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `store` (object | null, required): The store this run chose from the postcode, or null when no postcode was given.
- `total` (integer | null, required): Number of products the page states.
- `hasMore` (boolean, required): True when a next page has products.

## FAQ

### What does "List Auchan deals" do?

List the products on promotion at the Auchan France store (auchan.fr), from its Promos page, one page of results at a time, in the order the site gives. Each deal has its id and reference (to pass to Get an Auchan product), name, brand, link, image, price in euros, the price before the discount and the discount sticker when the site shows them, the promotion flags (for example "2+1 offert", "10€ offerts*"), rating, review count, availability and delivery lines, and seller. Returns the department tabs of the Promos page: pass one tab id as tab to list that department's promotions only. Auchan shows grocery prices only for a chosen store: pass a postcode and the script chooses the nearest drive or Click & Collect store the site lists for it, as a guest. Without a postcode, grocery prices are null. A page past the end returns an empty list.

### How do I automatically list Auchan deals on auchan.fr?

Ask an AI agent connected to Reduck to run reduck/auchan.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.fr/list_deals

### Is there a auchan.fr API to list Auchan deals?

You do not need one. "List Auchan deals" drives the real auchan.fr pages in a browser, so it works whether or not auchan.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page, postcode.

### What does it return?

It returns tab, url, page, tabs, deals, store, total, hasMore.

### Do I need to be logged in to auchan.fr?

No. It only uses pages of auchan.fr that are reachable without signing in.

### Does it change anything on auchan.fr, or only read data?

It only reads. It looks things up on auchan.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auchan.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auchan.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auchan.fr/list_deals
