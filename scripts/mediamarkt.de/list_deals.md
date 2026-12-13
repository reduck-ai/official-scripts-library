# List MediaMarkt deals

Automatically list MediaMarkt deals on mediamarkt.de. List the products on a deals page of MediaMarkt Germany (mediamarkt.de): its page of offers and promotions (Angebote) by default, or another deals page by its id from tabs, for example the outlet, the offers of one category or a promotion of the moment. Each deal has its product id, link, title, brand, picture, price and struck-through price before the discount in euros with what that price is (recommended price, or lowest price of the last 30 days), discount, rating, review count, seller, whether delivery is free, and the section of the page it is in. A product the page shows without a struck-through price has list_price null. Returns in tabs the deals pages that the shop's menu and the opened page link to. A page made of sections (campaign/...) gives the first products of each section; a list page (promo-list/...) gives 12 products at a time: pass next_cursor back as cursor, until it is null. The deals pages change with the shop's promotions; a page that is not online is refused. Pass a product_id to Get MediaMarkt product for its delivery dates. Texts are in German.

- Site: mediamarkt.de
- Address: `reduck/mediamarkt.de/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mediamarkt.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example campaign/restposten (the outlet). Omit for the shop's page of offers and promotions.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages that the shop's menu and the opened page link to.
- `deals` (array, required): The products of the page, in the site's order.
- `next_cursor` (integer | null, required): Pass it as cursor for the next products. Null on the last page, and for a page made of sections.
- `total_results` (integer | null, required): Number of products of a list page (promo-list). Null for a page made of sections, which states none.

## FAQ

### What does "List MediaMarkt deals" do?

List the products on a deals page of MediaMarkt Germany (mediamarkt.de): its page of offers and promotions (Angebote) by default, or another deals page by its id from tabs, for example the outlet, the offers of one category or a promotion of the moment. Each deal has its product id, link, title, brand, picture, price and struck-through price before the discount in euros with what that price is (recommended price, or lowest price of the last 30 days), discount, rating, review count, seller, whether delivery is free, and the section of the page it is in. A product the page shows without a struck-through price has list_price null. Returns in tabs the deals pages that the shop's menu and the opened page link to. A page made of sections (campaign/...) gives the first products of each section; a list page (promo-list/...) gives 12 products at a time: pass next_cursor back as cursor, until it is null. The deals pages change with the shop's promotions; a page that is not online is refused. Pass a product_id to Get MediaMarkt product for its delivery dates. Texts are in German.

### How do I automatically list MediaMarkt deals on mediamarkt.de?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/list_deals

### Is there a mediamarkt.de API to list MediaMarkt deals?

You do not need one. "List MediaMarkt deals" drives the real mediamarkt.de pages in a browser, so it works whether or not mediamarkt.de offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to mediamarkt.de?

No. It only uses pages of mediamarkt.de that are reachable without signing in.

### Does it change anything on mediamarkt.de, or only read data?

It only reads. It looks things up on mediamarkt.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mediamarkt.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mediamarkt.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mediamarkt.de/list_deals
