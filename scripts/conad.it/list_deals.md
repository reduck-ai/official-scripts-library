# List Conad deals

Automatically list Conad deals on conad.it. List the products on offer in Conad's online shop (spesaonline.conad.it), one page of 30 at a time: each with its price, its price before the discount, its price with a Conad card, discount label, end of the offer, price per unit, quantity, picture and badges. Offers depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), and ships_to names it. Without tab, it reads the offers for everyone; tabs lists the shop's offers pages, whose id can be passed back as tab, for example the offers with a Conad card, which are the only ones in some stores. Sort orders and filters are the shop's own. deals is empty when the store has no offer on that page.

- Site: conad.it
- Address: `reduck/conad.it/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conad.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conad.it/list_deals
```

## Input

- `tab` (string, optional): An offers page of the shop, by its id from tabs, for example offerte-con-carta-conad (offers with a Conad card). Default: offerte-per-tutti, the offers for everyone.
- `page` (integer, optional): Page of the offers, 30 products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the shop: ril (relevance, the default), nuovo (newest), nome-asc, nome-desc, prezzo-asc (cheapest first), prezzo-desc, prezzokg-asc (cheapest per kg or litre first), prezzokg-desc, sconto-desc (largest discount first).
- `limit` (integer, optional): The most products to return from the page. Default: all of them.
- `zipCode` (string, optional): Italian postcode: the offers are those of the pickup store nearest to it. Default 20121 (Milano).
- `refinements` (array, optional): Filters as group:value, from the refinements of an earlier call, for example "brand:CONAD". Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the offers page. Null when it has none.
- `total` (integer, required): The number of products the shop counts on this offers page.
- `currency` (string, required)
- `refinements` (array, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Conad deals" do?

List the products on offer in Conad's online shop (spesaonline.conad.it), one page of 30 at a time: each with its price, its price before the discount, its price with a Conad card, discount label, end of the offer, price per unit, quantity, picture and badges. Offers depend on the store: zipCode chooses the pickup store nearest to an Italian postcode (20121 Milano by default), and ships_to names it. Without tab, it reads the offers for everyone; tabs lists the shop's offers pages, whose id can be passed back as tab, for example the offers with a Conad card, which are the only ones in some stores. Sort orders and filters are the shop's own. deals is empty when the store has no offer on that page.

### How do I automatically list Conad deals on conad.it?

Ask an AI agent connected to Reduck to run reduck/conad.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/list_deals

### Is there a conad.it API to list Conad deals?

You do not need one. "List Conad deals" drives the real conad.it pages in a browser, so it works whether or not conad.it offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, zipCode, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, refinements, has_next_page.

### Do I need to be logged in to conad.it?

No. It only uses pages of conad.it that are reachable without signing in.

### Does it change anything on conad.it, or only read data?

It only reads. It looks things up on conad.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conad.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conad.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conad.it/list_deals
