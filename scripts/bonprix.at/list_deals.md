# List bonprix Austria deals

Automatically list bonprix Austria deals on bonprix.at. List the products that bonprix Austria (bonprix.at: fashion, shoes, home) sells below their earlier price, on its SALE pages, in the shop's order. Each deal has its id and link (Get bonprix Austria product takes both), name, the colour shown, price in euros, the price before the discount, discount, badges, pictures and every colour with its own price. tabs lists the SALE pages linked from the page that was read: women (the default), men, children, home, and their sections such as shoes or at least 50% off; pass an id back as tab to read that page. Optional: a sort order, a price range, and filters taken from refinements as id:value. Pass next_cursor back as cursor for the next products; it is null at the end. When no product matches the filters, deals is empty. A SALE page that does not exist is refused. The cards show no rating, stock or delivery line, so these fields are null. Texts are in German.

- Site: bonprix.at
- Address: `reduck/bonprix.at/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.at/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.at/list_deals
```

## Input

- `tab` (string, optional): A SALE page, by its id from tabs: damen-sale (women, the default), herren-sale (men), kinder-sale (children), wohnen-sale (home), damen-sale-schuhe (women's shoes).
- `sort` (string, optional): Order: popular (the shop's default), price_asc, price_desc, discount (highest reduction), newest, rating (best rated).
- `limit` (integer, optional): How many products to return at most.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.
- `price_max` (integer, optional): Highest price, in whole euros.
- `price_min` (integer, optional): Lowest price, in whole euros.
- `refinements` (array, optional): Filters as id:value, from refinements of an earlier call for the same tab: suchfarbe:8 (black), reduzierungsprozent:>50 (at least 50% off). Values of one filter are alternatives; different filters all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the SALE page.
- `currency` (string, required): ISO 4217 code of every price.
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `total_results` (integer, required)

## FAQ

### What does "List bonprix Austria deals" do?

List the products that bonprix Austria (bonprix.at: fashion, shoes, home) sells below their earlier price, on its SALE pages, in the shop's order. Each deal has its id and link (Get bonprix Austria product takes both), name, the colour shown, price in euros, the price before the discount, discount, badges, pictures and every colour with its own price. tabs lists the SALE pages linked from the page that was read: women (the default), men, children, home, and their sections such as shoes or at least 50% off; pass an id back as tab to read that page. Optional: a sort order, a price range, and filters taken from refinements as id:value. Pass next_cursor back as cursor for the next products; it is null at the end. When no product matches the filters, deals is empty. A SALE page that does not exist is refused. The cards show no rating, stock or delivery line, so these fields are null. Texts are in German.

### How do I automatically list bonprix Austria deals on bonprix.at?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/list_deals

### Is there a bonprix.at API to list bonprix Austria deals?

You do not need one. "List bonprix Austria deals" drives the real bonprix.at pages in a browser, so it works whether or not bonprix.at offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, price_max, price_min, refinements.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, refinements, total_results.

### Do I need to be logged in to bonprix.at?

No. It only uses pages of bonprix.at that are reachable without signing in.

### Does it change anything on bonprix.at, or only read data?

It only reads. It looks things up on bonprix.at and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.at/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.at/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.at/list_deals
