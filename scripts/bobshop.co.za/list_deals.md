# List Bob Shop deals

Automatically list Bob Shop deals on bobshop.co.za. List the products of a promotion page of Bob Shop (bobshop.co.za), the South African marketplace. Each reduced product has its price in rand, its list_price (the struck-through price) and its discount label; every product has its seller, condition and pictures. tabs lists the promotions the site's menu offers now (Weekend Specials, Snap Friday, seasonal showcases), each with the id to pass as tab. Without tab, the script reads Weekend Specials with the site's Buy now filter on; its products are on sale from Friday 3 pm to Sunday midnight, and a seasonal showcase usually has more reduced products on sale on the other days. A promotion also shows products that are not reduced, whose list_price is null, and auctions, whose price is the current or starting bid: Snap Friday and Crazy Wednesday hold auctions only. status, opens_at and ends_at say if a product is on sale now. Pass next_cursor back as cursor for the next page; it is null on the last one. Promotions change with the season.

- Site: bobshop.co.za
- Address: `reduck/bobshop.co.za/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bobshop.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/list_deals
```

## Input

- `tab` (string, optional): A promotion, by its id from tabs, for example /showcase/Shop-like-Santa. Omit for Weekend Specials with the site's Buy now filter on; /static/WeekendSpecials.html gives it with its auctions first.
- `cursor` (string, optional): next_cursor of the previous page. It already names its promotion: leave tab out.

## Output

- `tab` (string | null, required): The id of the promotion read. Null for a page read by its cursor.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): Every product of the promotion's page. A reduced one has a list_price.
- `title` (string, required)
- `next_cursor` (string | null, required)

## FAQ

### What does "List Bob Shop deals" do?

List the products of a promotion page of Bob Shop (bobshop.co.za), the South African marketplace. Each reduced product has its price in rand, its list_price (the struck-through price) and its discount label; every product has its seller, condition and pictures. tabs lists the promotions the site's menu offers now (Weekend Specials, Snap Friday, seasonal showcases), each with the id to pass as tab. Without tab, the script reads Weekend Specials with the site's Buy now filter on; its products are on sale from Friday 3 pm to Sunday midnight, and a seasonal showcase usually has more reduced products on sale on the other days. A promotion also shows products that are not reduced, whose list_price is null, and auctions, whose price is the current or starting bid: Snap Friday and Crazy Wednesday hold auctions only. status, opens_at and ends_at say if a product is on sale now. Pass next_cursor back as cursor for the next page; it is null on the last one. Promotions change with the season.

### How do I automatically list Bob Shop deals on bobshop.co.za?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/list_deals

### Is there a bobshop.co.za API to list Bob Shop deals?

You do not need one. "List Bob Shop deals" drives the real bobshop.co.za pages in a browser, so it works whether or not bobshop.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor.

### Do I need to be logged in to bobshop.co.za?

No. It only uses pages of bobshop.co.za that are reachable without signing in.

### Does it change anything on bobshop.co.za, or only read data?

It only reads. It looks things up on bobshop.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bobshop.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bobshop.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bobshop.co.za/list_deals
