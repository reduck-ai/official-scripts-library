# List A101 deals

Automatically list A101 deals on a101.com.tr. List the products of a deals page of A101 (a101.com.tr), the Turkish discount supermarket, 60 per page. Each deal has its id, storefront (kapida: groceries, ekstra: electronics, home and clothing), link, name, brand, category, price and price before the discount in Turkish lira, discount label, promotion with its dates when the shop gives them, pictures, badges and whether delivery is free. Without a tab it reads Haftanın Yıldızları, the weekly discounts on groceries. tabs lists the deals pages the shop links to, such as Aldın Aldın for groceries (kapida/aldin-aldin) and for the rest (ekstra/aldin-aldin); an Ekstra tab lists more of them. tab reads one of them by its id. The Aldın Aldın pages mix discounts and special buys that show no price before a discount: list_price is then null. Pass next_cursor back as cursor for the next page; it is null on the last one, and a page past the last returns an empty list. A deals page that is no longer online is refused. Pass url to Get A101 product for the stock and delivery lines.

- Site: a101.com.tr
- Address: `reduck/a101.com.tr/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/a101.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, e.g. ekstra/aldin-aldin. Omit for Haftanın Yıldızları, the weekly discounts on groceries.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `page` (integer, optional)
- `title` (string | null, optional)

## FAQ

### What does "List A101 deals" do?

List the products of a deals page of A101 (a101.com.tr), the Turkish discount supermarket, 60 per page. Each deal has its id, storefront (kapida: groceries, ekstra: electronics, home and clothing), link, name, brand, category, price and price before the discount in Turkish lira, discount label, promotion with its dates when the shop gives them, pictures, badges and whether delivery is free. Without a tab it reads Haftanın Yıldızları, the weekly discounts on groceries. tabs lists the deals pages the shop links to, such as Aldın Aldın for groceries (kapida/aldin-aldin) and for the rest (ekstra/aldin-aldin); an Ekstra tab lists more of them. tab reads one of them by its id. The Aldın Aldın pages mix discounts and special buys that show no price before a discount: list_price is then null. Pass next_cursor back as cursor for the next page; it is null on the last one, and a page past the last returns an empty list. A deals page that is no longer online is refused. Pass url to Get A101 product for the stock and delivery lines.

### How do I automatically list A101 deals on a101.com.tr?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/list_deals

### Is there a a101.com.tr API to list A101 deals?

You do not need one. "List A101 deals" drives the real a101.com.tr pages in a browser, so it works whether or not a101.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, page, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to a101.com.tr?

No. It only uses pages of a101.com.tr that are reachable without signing in.

### Does it change anything on a101.com.tr, or only read data?

It only reads. It looks things up on a101.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/a101.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/a101.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/a101.com.tr/list_deals
