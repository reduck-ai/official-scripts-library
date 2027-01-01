# List bonprix.fr deals

Automatically list bonprix.fr deals on bonprix.fr. List the reduced products of bonprix France (bonprix.fr: fashion, lingerie, shoes, home) from its Promos section, in the shop's order. Each deal has its link and id (Get bonprix.fr product takes both), name, the colour shown, price in euros, the struck-through price, discount, coupon, pictures and every colour with its own price. tabs lists the sections of the Promos (women, men, children, home, and their parts such as lingerie or under 10 euros); pass an id back as tab to read that section only. Optional: a sort order, a price range, a minimum discount and filters as id:value. Pass next_cursor back as cursor for the next products; it is null at the end. When no product matches, deals is empty. A section that does not exist is refused. The cards show no rating, stock or delivery line, so these fields are null. Texts are in French.

- Site: bonprix.fr
- Address: `reduck/bonprix.fr/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/list_deals
```

## Input

- `tab` (string, optional): A section of the Promos, by its id from tabs, such as 3796 (men). Default 3794: all of them.
- `sort` (string, optional): Order: default (the shop's own), newest, popularity, price_asc, price_desc.
- `limit` (integer, optional): How many products to return at most.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.
- `price_max` (integer, optional): Highest price, in whole euros, compared as price_min.
- `price_min` (integer, optional): Lowest price, in whole euros. The shop compares the prices of all the colours and sizes of a product.
- `refinements` (array, optional): Filters as id:value, such as color:noir or size:38, with the ids and values that Search bonprix.fr products gives in refinements. Values of one filter are alternatives; different filters all apply.
- `min_discount` (integer, optional): Minimum discount in percent, among the steps the shop offers.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The heading of the page.
- `currency` (string, required): ISO 4217 code of every price.
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List bonprix.fr deals" do?

List the reduced products of bonprix France (bonprix.fr: fashion, lingerie, shoes, home) from its Promos section, in the shop's order. Each deal has its link and id (Get bonprix.fr product takes both), name, the colour shown, price in euros, the struck-through price, discount, coupon, pictures and every colour with its own price. tabs lists the sections of the Promos (women, men, children, home, and their parts such as lingerie or under 10 euros); pass an id back as tab to read that section only. Optional: a sort order, a price range, a minimum discount and filters as id:value. Pass next_cursor back as cursor for the next products; it is null at the end. When no product matches, deals is empty. A section that does not exist is refused. The cards show no rating, stock or delivery line, so these fields are null. Texts are in French.

### How do I automatically list bonprix.fr deals on bonprix.fr?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/list_deals

### Is there a bonprix.fr API to list bonprix.fr deals?

You do not need one. "List bonprix.fr deals" drives the real bonprix.fr pages in a browser, so it works whether or not bonprix.fr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, price_max, price_min, refinements, min_discount.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, total_results.

### Do I need to be logged in to bonprix.fr?

No. It only uses pages of bonprix.fr that are reachable without signing in.

### Does it change anything on bonprix.fr, or only read data?

It only reads. It looks things up on bonprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.fr/list_deals
