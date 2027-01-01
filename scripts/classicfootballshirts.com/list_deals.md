# List Classic Football Shirts deals

Automatically list Classic Football Shirts deals on classicfootballshirts.com. List the reduced products of Classic Football Shirts (classicfootballshirts.com, US store), one page at a time, from its deals pages: the Weekly Deals by default, or another one by its id from tabs (Clearance, Classic Clearance, Current Season Clearance, Permanent Price Drops). Each deal has its id and URL (Get Classic Football Shirts product takes both), SKU, name, condition, price, price before the discount, discount label and picture. Only the products that show a price before a discount are returned, so a page can hold fewer deals than limit; total counts all the products of the place. deals_end is the end of the Weekly Deals, in the page's words. Also returns tabs, the filters of the place, with the values that the filters input takes, and has_next_page. Prices are in the currency the store shows, US dollars in the United States. A card shows no stock, delivery or rating: Get Classic Football Shirts product gives the stock and the delivery. deals is empty when the place has no reduced product, and on a page past the last one.

- Site: classicfootballshirts.com
- Address: `reduck/classicfootballshirts.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/classicfootballshirts.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the shop, by its id from tabs, for example clearance. Default: the Weekly Deals.
- `page` (integer, optional): Page of the place. has_next_page says when to stop.
- `sort` (string, optional): Sort order: position (Featured), created_at (Recently Added), price_asc, price_desc, name_asc (Season Oldest), name_desc (Season Newest), name (Name).
- `limit` (integer, optional): Products per page, from the shop's own choices.
- `filters` (array, optional): Filters as id:value, from filters of an earlier call with the same tab, for example size_product:M. Values of one filter are alternatives; different filters all apply.
- `price_max` (integer, optional): Highest price of the shop's price range, in the store's currency.
- `price_min` (integer, optional): Lowest price of the shop's price range, in the store's currency.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals pages in the shop's menu.
- `deals` (array, required)
- `total` (integer | null, required): The number of products of the place, reduced or not. Null when it has none.
- `filters` (array, required)
- `deals_end` (string | null, required): When the deals of the place end, in the page's words, for example "5th January at 5pm (UK Time)". Null when the page gives no end.
- `has_next_page` (boolean, required)

## FAQ

### What does "List Classic Football Shirts deals" do?

List the reduced products of Classic Football Shirts (classicfootballshirts.com, US store), one page at a time, from its deals pages: the Weekly Deals by default, or another one by its id from tabs (Clearance, Classic Clearance, Current Season Clearance, Permanent Price Drops). Each deal has its id and URL (Get Classic Football Shirts product takes both), SKU, name, condition, price, price before the discount, discount label and picture. Only the products that show a price before a discount are returned, so a page can hold fewer deals than limit; total counts all the products of the place. deals_end is the end of the Weekly Deals, in the page's words. Also returns tabs, the filters of the place, with the values that the filters input takes, and has_next_page. Prices are in the currency the store shows, US dollars in the United States. A card shows no stock, delivery or rating: Get Classic Football Shirts product gives the stock and the delivery. deals is empty when the place has no reduced product, and on a page past the last one.

### How do I automatically list Classic Football Shirts deals on classicfootballshirts.com?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/list_deals

### Is there a classicfootballshirts.com API to list Classic Football Shirts deals?

You do not need one. "List Classic Football Shirts deals" drives the real classicfootballshirts.com pages in a browser, so it works whether or not classicfootballshirts.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, total, filters, deals_end, has_next_page.

### Do I need to be logged in to classicfootballshirts.com?

No. It only uses pages of classicfootballshirts.com that are reachable without signing in.

### Does it change anything on classicfootballshirts.com, or only read data?

It only reads. It looks things up on classicfootballshirts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/classicfootballshirts.com/list_deals
