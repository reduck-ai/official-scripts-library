# List ABC-MART deals

Automatically list ABC-MART deals on abc-mart.net. List the products ABC-MART (abc-mart.net), the Japanese shoe shop, sells on sale now, one page of up to 60 at a time: each product's id and URL (Get ABC-MART product takes both), name, full name with its colour, brand, gender, sale price in yen with tax, price before the discount, discount label such as 20％OFF, badges and picture. Without a tab, reads all sale products in stock. tabs lists the places of deals: all sale products, then each campaign of the shop's sale page (for example a year-end sale or one brand's sale); pass an id back as tab. Campaigns change with the season, so an old id can stop working and fail with cause "not_found". Pass next_cursor back as cursor for the next page; it is null on the last page. ABC-MART shows at most 17 pages of a place. A product marked GOOD PRICE has a special price with no earlier price, so list_price is null. When a place has no reduced product, deals is empty. The products of its GRAND STAGE store are not included. Texts are in Japanese.

- Site: abc-mart.net
- Address: `reduck/abc-mart.net/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abc-mart.net/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/list_deals
```

## Input

- `tab` (string, optional): A place of deals, by its id from tabs. Omit, or give sale, for all sale products.
- `sort` (string, optional): The site's sort orders: 新着順, おすすめ順, 人気順, 割引率が高い順, 価格が安い順, 価格が高い順. Omit for the order the place itself opens with.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): Null for a campaign page, which gives no count.
- `currency` (string, required)
- `next_cursor` (integer | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List ABC-MART deals" do?

List the products ABC-MART (abc-mart.net), the Japanese shoe shop, sells on sale now, one page of up to 60 at a time: each product's id and URL (Get ABC-MART product takes both), name, full name with its colour, brand, gender, sale price in yen with tax, price before the discount, discount label such as 20％OFF, badges and picture. Without a tab, reads all sale products in stock. tabs lists the places of deals: all sale products, then each campaign of the shop's sale page (for example a year-end sale or one brand's sale); pass an id back as tab. Campaigns change with the season, so an old id can stop working and fail with cause "not_found". Pass next_cursor back as cursor for the next page; it is null on the last page. ABC-MART shows at most 17 pages of a place. A product marked GOOD PRICE has a special price with no earlier price, so list_price is null. When a place has no reduced product, deals is empty. The products of its GRAND STAGE store are not included. Texts are in Japanese.

### How do I automatically list ABC-MART deals on abc-mart.net?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/list_deals

### Is there a abc-mart.net API to list ABC-MART deals?

You do not need one. "List ABC-MART deals" drives the real abc-mart.net pages in a browser, so it works whether or not abc-mart.net offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, total, currency, next_cursor.

### Do I need to be logged in to abc-mart.net?

No. It only uses pages of abc-mart.net that are reachable without signing in.

### Does it change anything on abc-mart.net, or only read data?

It only reads. It looks things up on abc-mart.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abc-mart.net/list_deals
