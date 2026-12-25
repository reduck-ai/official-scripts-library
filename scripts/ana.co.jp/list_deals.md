# List ANA Mall deals

Automatically list ANA Mall deals on ana.co.jp. List the products on sale at ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan: those the mall sells below their regular price. Returns one page of about 200 deals (limit keeps the first ones), each with its id and link (Get ANA Mall product takes both), name, price in yen, regular price, discount label such as 46%OFF, picture, rating, shop, free-delivery line, coupon and whether it is sponsored. tabs are the categories of the sale: pass the id of one as tab to list that category only, and tabs then also gives its subcategories. Pass next_cursor back as cursor for the next page; it is null on the last page. prefecture is the place of delivery (Tokyo by default): it decides which products have free delivery. A tab with no product on sale gives an empty list with the mall's message. Texts are in Japanese.

- Site: ana.co.jp
- Address: `reduck/ana.co.jp/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ana.co.jp/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/list_deals
```

## Input

- `tab` (string, optional): A category of the sale, by its id from tabs. Omit for the whole sale.
- `sort` (string, optional): The mall's sort orders.
- `limit` (integer, optional): How many deals of the page to return, from the first.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `price_max` (integer, optional): In yen.
- `price_min` (integer, optional): In yen.
- `prefecture` (string, optional): Prefecture of Japan to deliver to, as the mall lists them.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `message` (string | null, required): The mall's message when nothing is on sale.
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `tab` (string | null, optional)
- `heading` (string | null, optional)

## FAQ

### What does "List ANA Mall deals" do?

List the products on sale at ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan: those the mall sells below their regular price. Returns one page of about 200 deals (limit keeps the first ones), each with its id and link (Get ANA Mall product takes both), name, price in yen, regular price, discount label such as 46%OFF, picture, rating, shop, free-delivery line, coupon and whether it is sponsored. tabs are the categories of the sale: pass the id of one as tab to list that category only, and tabs then also gives its subcategories. Pass next_cursor back as cursor for the next page; it is null on the last page. prefecture is the place of delivery (Tokyo by default): it decides which products have free delivery. A tab with no product on sale gives an empty list with the mall's message. Texts are in Japanese.

### How do I automatically list ANA Mall deals on ana.co.jp?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/list_deals

### Is there a ana.co.jp API to list ANA Mall deals?

You do not need one. "List ANA Mall deals" drives the real ana.co.jp pages in a browser, so it works whether or not ana.co.jp offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, price_max, price_min, prefecture.

### What does it return?

It returns tab, url, tabs, deals, heading, message, next_cursor, total_results.

### Do I need to be logged in to ana.co.jp?

No. It only uses pages of ana.co.jp that are reachable without signing in.

### Does it change anything on ana.co.jp, or only read data?

It only reads. It looks things up on ana.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ana.co.jp/list_deals
