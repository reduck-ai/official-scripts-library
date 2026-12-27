# List Botland deals

Automatically list Botland deals on botland.com.pl. List the products Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, sells at a reduced price, one page at a time. The default is its Promocje page: every product below its regular price. tabs lists the deals pages the shop links to (for example Promocje and Outlet), and tab reads one of them by its id. Each deal has its product id, link, name, article number, price in zloty (PLN) with VAT and without, the price before the discount, the lowest price of the last 30 days, picture, dispatch or stock line, rating, review count and badges. An outlet product usually shows no earlier price: list_price is then null. Takes the shop's sort orders, price range and filters. Pass next_cursor back as cursor for the next page; it is null on the last one. An unknown tab is refused with the list of the current ones. Texts are in Polish.

- Site: botland.com.pl
- Address: `reduck/botland.com.pl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/botland.com.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. The default is promocje, all the reduced products.
- `sort` (string, optional): The shop's sort order.
- `cursor` (integer, optional): next_cursor of the previous page. Omit it for the first.
- `filters` (array, optional): Filters, each as group:value taken from filters of an earlier call, for example "producent:arduino" or "w-magazynie:1" (in stock). Values of one group are alternatives; different groups all apply.
- `page_size` (integer, optional): Products per page, as the shop offers: 24, 48 or 120.
- `price_max` (number, optional): Highest price in zloty (PLN), VAT included.
- `price_min` (number, optional): Lowest price in zloty (PLN), VAT included.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages the shop links to. Pass an id back as tab.
- `deals` (array, required): The products in page order. Empty when the page has none.
- `filters` (array, required): The filters the page offers.
- `currency` (string | null, required): The currency of the prices, as a code: PLN.
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)

## FAQ

### What does "List Botland deals" do?

List the products Botland (botland.com.pl), a Polish shop for electronics, robotics and 3D printing, sells at a reduced price, one page at a time. The default is its Promocje page: every product below its regular price. tabs lists the deals pages the shop links to (for example Promocje and Outlet), and tab reads one of them by its id. Each deal has its product id, link, name, article number, price in zloty (PLN) with VAT and without, the price before the discount, the lowest price of the last 30 days, picture, dispatch or stock line, rating, review count and badges. An outlet product usually shows no earlier price: list_price is then null. Takes the shop's sort orders, price range and filters. Pass next_cursor back as cursor for the next page; it is null on the last one. An unknown tab is refused with the list of the current ones. Texts are in Polish.

### How do I automatically list Botland deals on botland.com.pl?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/list_deals

### Is there a botland.com.pl API to list Botland deals?

You do not need one. "List Botland deals" drives the real botland.com.pl pages in a browser, so it works whether or not botland.com.pl offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters, page_size, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, filters, currency, next_cursor, total_results.

### Do I need to be logged in to botland.com.pl?

No. It only uses pages of botland.com.pl that are reachable without signing in.

### Does it change anything on botland.com.pl, or only read data?

It only reads. It looks things up on botland.com.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/botland.com.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/botland.com.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/botland.com.pl/list_deals
