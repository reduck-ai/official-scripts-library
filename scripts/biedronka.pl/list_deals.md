# List Biedronka deals

Automatically list Biedronka deals on biedronka.pl. List the products on promotion in the online shop of Biedronka (home.biedronka.pl, the "Sklep online" of biedronka.pl), page by page: id, name, url, brand, price in złoty, the crossed-out price with the label that says what it is (the lowest price of the last 30 days, or the price after the promotion), discount and promotion badges, picture and stock text. Without tab it reads the shop's promotions page; tabs gives its sections (electronics, home, children…) and the outlet, whose id can be passed as tab. A sort order and a price range are optional. Pass next_cursor back as cursor for the next page; it is null on the last one. The weekly offers sold only in the stores are not included.

- Site: biedronka.pl
- Address: `reduck/biedronka.pl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biedronka.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/list_deals
```

## Input

- `tab` (string, optional): A deals page of the shop, by its id from tabs (for example promocje-elektronika or outlet). Omit for the promotions page.
- `sort` (string, optional): Sort order. Omit for the page's own.
- `limit` (integer, optional): Products per page. The shop shows 24.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Maximum price, in złoty.
- `minPrice` (number, optional): Minimum price, in złoty.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): The number of products the page counts.
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Biedronka deals" do?

List the products on promotion in the online shop of Biedronka (home.biedronka.pl, the "Sklep online" of biedronka.pl), page by page: id, name, url, brand, price in złoty, the crossed-out price with the label that says what it is (the lowest price of the last 30 days, or the price after the promotion), discount and promotion badges, picture and stock text. Without tab it reads the shop's promotions page; tabs gives its sections (electronics, home, children…) and the outlet, whose id can be passed as tab. A sort order and a price range are optional. Pass next_cursor back as cursor for the next page; it is null on the last one. The weekly offers sold only in the stores are not included.

### How do I automatically list Biedronka deals on biedronka.pl?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/list_deals

### Is there a biedronka.pl API to list Biedronka deals?

You do not need one. "List Biedronka deals" drives the real biedronka.pl pages in a browser, so it works whether or not biedronka.pl offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, maxPrice, minPrice.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to biedronka.pl?

No. It only uses pages of biedronka.pl that are reachable without signing in.

### Does it change anything on biedronka.pl, or only read data?

It only reads. It looks things up on biedronka.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biedronka.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biedronka.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biedronka.pl/list_deals
