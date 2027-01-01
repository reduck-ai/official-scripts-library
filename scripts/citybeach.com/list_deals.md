# List City Beach deals

Automatically list City Beach deals on citybeach.com. List the reduced products of City Beach (citybeach.com, the Australian surf, skate and fashion shop), 48 a page. Without tab, it reads the whole Sale section, outlet included. tabs lists the deals places of the shop's menu now, each with its id: the parts of the sale (sale/womens, sale/mens/shoes, sale/outlet, sale/outlet/last-chance, sale/womens-under-%2450) and the multi-buy pages (womens/featured/2-for-deals); pass one back as tab to read that place. Takes the shop's sort orders (Biggest Saving, price and others, by id from sorts), a price range and the filters of the page. Each deal has id and url (Get City Beach product takes either), name, brand, price in Australian dollars, the struck-through price as list_price, the coupon (a multi-buy offer such as "Any 2 Styles for $30"), promotion labels, badges (50% OFF, NEW TO SALE), picture, colours and the sizes in stock. On a multi-buy page, a product at its regular price has a null list_price: its deal is the coupon. The cards show no delivery line or rating. A place with no product now returns an empty list, and a tab the shop does not have fails with cause not_found.

- Site: citybeach.com
- Address: `reduck/citybeach.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citybeach.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citybeach.com/list_deals
```

## Input

- `tab` (string, optional): A deals place of the shop, by its id from tabs, for example sale/womens. Default: the whole sale.
- `page` (integer, optional): Page of 48 products. has_next_page says when to stop.
- `sort` (string, optional): A sort order, by its id from sorts, for example "Biggest Saving" or price-low-to-high. Omit for the shop's own order. An order that the page does not offer is refused.
- `price_max` (number, optional): Maximum price, in Australian dollars.
- `price_min` (number, optional): Minimum price, in Australian dollars.
- `refinements` (array, optional): Filters of the page, each as group:value, from filters of an earlier call for the same tab, for example "brand:Champion" or "size:L". Values of one group are alternatives; different groups all apply. A filter that the page does not offer is refused.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals places of the shop's menu.
- `deals` (array, required)
- `sorts` (array, required)
- `title` (string | null, required): The title of the page that was read.
- `filters` (array, required)
- `currency` (string | null, required): ISO 4217 code of every price of this result. Null when there is no price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List City Beach deals" do?

List the reduced products of City Beach (citybeach.com, the Australian surf, skate and fashion shop), 48 a page. Without tab, it reads the whole Sale section, outlet included. tabs lists the deals places of the shop's menu now, each with its id: the parts of the sale (sale/womens, sale/mens/shoes, sale/outlet, sale/outlet/last-chance, sale/womens-under-%2450) and the multi-buy pages (womens/featured/2-for-deals); pass one back as tab to read that place. Takes the shop's sort orders (Biggest Saving, price and others, by id from sorts), a price range and the filters of the page. Each deal has id and url (Get City Beach product takes either), name, brand, price in Australian dollars, the struck-through price as list_price, the coupon (a multi-buy offer such as "Any 2 Styles for $30"), promotion labels, badges (50% OFF, NEW TO SALE), picture, colours and the sizes in stock. On a multi-buy page, a product at its regular price has a null list_price: its deal is the coupon. The cards show no delivery line or rating. A place with no product now returns an empty list, and a tab the shop does not have fails with cause not_found.

### How do I automatically list City Beach deals on citybeach.com?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/list_deals

### Is there a citybeach.com API to list City Beach deals?

You do not need one. "List City Beach deals" drives the real citybeach.com pages in a browser, so it works whether or not citybeach.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, title, filters, currency, has_next_page, total_results.

### Do I need to be logged in to citybeach.com?

No. It only uses pages of citybeach.com that are reachable without signing in.

### Does it change anything on citybeach.com, or only read data?

It only reads. It looks things up on citybeach.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citybeach.com/list_deals
