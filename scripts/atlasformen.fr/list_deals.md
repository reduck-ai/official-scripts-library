# List Atlas for Men deals

Automatically list Atlas for Men deals on atlasformen.fr. List the products that Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories) sells below their regular price, from the deals pages of its menu, 24 products a page: Déstockage (clearance), and the offer on full-price items bought together. tabs gives these pages; pass an id back as tab, or omit it for the first one. Each deal has its reference, link (Get Atlas for Men product takes either), name, brand, price in euros, struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, colours, sizes with their stock, pictures and rating. Optional: the site's sort orders, a price range, and its filters, by their values from refinements. A page can hold fewer than 24 deals, as products with no reduction are left out: has_next_page says when to stop. A page past the last one, or a deals page with nothing today, gives an empty list. A tab or a filter the site does not offer is refused with an error that lists them. Cards show no number of reviews and no delivery date, so review_count is null. Texts are in French.

- Site: atlasformen.fr
- Address: `reduck/atlasformen.fr/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/atlasformen.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs. Omit for the first one of the menu.
- `page` (integer, optional): Page of the list. has_next_page says when to stop.
- `sort` (string, optional): price_min (cheapest first), price_max (most expensive first) or promotion. Omit for the site's own order.
- `price_max` (integer, optional): Maximum price in euros.
- `price_min` (integer, optional): Minimum price in euros.
- `refinements` (array, optional): Filters as group:value, for example univers:homme or taille:L, taken from refinements of an earlier call. Values of one group are alternatives; different groups all apply.

## Output

- `tab` (string, required)
- `url` (string | null, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages of the site's menu.
- `deals` (array, required)
- `title` (string | null, required)
- `currency` (string, required)
- `refinements` (array, required): The filters the site offers for this list.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The number of products the site counts in this list.

## FAQ

### What does "List Atlas for Men deals" do?

List the products that Atlas for Men France (atlasformen.fr: outdoor clothing, shoes and accessories) sells below their regular price, from the deals pages of its menu, 24 products a page: Déstockage (clearance), and the offer on full-price items bought together. tabs gives these pages; pass an id back as tab, or omit it for the first one. Each deal has its reference, link (Get Atlas for Men product takes either), name, brand, price in euros, struck-through price, discount, coupon (the offer to activate in the basket, with its condition and the price it gives), badges, seller, colours, sizes with their stock, pictures and rating. Optional: the site's sort orders, a price range, and its filters, by their values from refinements. A page can hold fewer than 24 deals, as products with no reduction are left out: has_next_page says when to stop. A page past the last one, or a deals page with nothing today, gives an empty list. A tab or a filter the site does not offer is refused with an error that lists them. Cards show no number of reviews and no delivery date, so review_count is null. Texts are in French.

### How do I automatically list Atlas for Men deals on atlasformen.fr?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/list_deals

### Is there a atlasformen.fr API to list Atlas for Men deals?

You do not need one. "List Atlas for Men deals" drives the real atlasformen.fr pages in a browser, so it works whether or not atlasformen.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, refinements, has_next_page, total_results.

### Do I need to be logged in to atlasformen.fr?

No. It only uses pages of atlasformen.fr that are reachable without signing in.

### Does it change anything on atlasformen.fr, or only read data?

It only reads. It looks things up on atlasformen.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/atlasformen.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/atlasformen.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/atlasformen.fr/list_deals
