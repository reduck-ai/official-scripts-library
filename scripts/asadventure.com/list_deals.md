# List A.S.Adventure deals

Automatically list A.S.Adventure deals on asadventure.com. List the products of the deals pages of A.S.Adventure (asadventure.com, Belgium), up to 48 at a time: each with its name, brand, colour, reduced price and price before the discount in euros, discount and other labels, rating, sizes in stock and pictures. By default it reads the shop's discounts page, or its outlet when there is no such page. tabs lists the shop's other deals pages (outlet, promotions, by department): pass an id back as tab to read that one. Take the ids from a call in the same language. The shop's sort orders, price range and filters apply. Pass next_cursor back as cursor for the next page; it is null on the last one. When badge is "Koppelverkoop" (a bundle sale), the reduced price holds only when any second product is bought with it. The shop can put a product with no discount on these pages: its list_price is then null. A page with no product gives an empty list.

- Site: asadventure.com
- Address: `reduck/asadventure.com/list_deals`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asadventure.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asadventure.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example promoties/kortingen/dames or outlet). Omit for the shop's discounts page.
- `sort` (string, optional): Sort order: bestselling (the shop's default), price, brand, be_v_saving_percentage,desc (highest discount first) or date_first_online,desc (newest first).
- `limit` (integer, optional): The most deals to return from the page.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first page.
- `filters` (array, optional): The shop's filters as group:value, for example be_gender_4mw:women. Take them from filters of an earlier call with include_filters.
- `language` (string, optional): Language of the shop: Dutch, French or English.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.
- `include_filters` (boolean, optional): Also return the filters the page offers, with their values.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages found on the shop.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `title` (string | null, optional): The name of the deals page, as the shop writes it.
- `filters` (array | null, optional): The filters the page offers, when include_filters is set. Null otherwise.
- `total_results` (integer, optional): The number of products the shop counts on this page.

## FAQ

### What does "List A.S.Adventure deals" do?

List the products of the deals pages of A.S.Adventure (asadventure.com, Belgium), up to 48 at a time: each with its name, brand, colour, reduced price and price before the discount in euros, discount and other labels, rating, sizes in stock and pictures. By default it reads the shop's discounts page, or its outlet when there is no such page. tabs lists the shop's other deals pages (outlet, promotions, by department): pass an id back as tab to read that one. Take the ids from a call in the same language. The shop's sort orders, price range and filters apply. Pass next_cursor back as cursor for the next page; it is null on the last one. When badge is "Koppelverkoop" (a bundle sale), the reduced price holds only when any second product is bought with it. The shop can put a product with no discount on these pages: its list_price is then null. A page with no product gives an empty list.

### How do I automatically list A.S.Adventure deals on asadventure.com?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/list_deals

### Is there a asadventure.com API to list A.S.Adventure deals?

You do not need one. "List A.S.Adventure deals" drives the real asadventure.com pages in a browser, so it works whether or not asadventure.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, filters, language, price_max, price_min, include_filters.

### What does it return?

It returns tab, url, tabs, deals, title, filters, next_cursor, total_results.

### Do I need to be logged in to asadventure.com?

No. It only uses pages of asadventure.com that are reachable without signing in.

### Does it change anything on asadventure.com, or only read data?

It only reads. It looks things up on asadventure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asadventure.com/list_deals
