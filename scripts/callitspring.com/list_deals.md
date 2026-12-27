# List Call It Spring deals

Automatically list Call It Spring deals on callitspring.com. List the products Call It Spring's Canadian online store (callitspring.com) sells below their regular price, from the sale pages of its menu: each with its id, handle and URL (which Get Call It Spring product takes), name, sale price and regular price in Canadian dollars, card badge, picture, colour, gender, sizes in stock and description. Without a tab it reads the store's main sale page (women's and men's shoes and bags); tabs lists the sale pages of the menu now (for example sale-women-footwear-boots, sale-men-final-sale), whose id can be passed back as tab. Takes the store's sorts, its filters and a price range. Pass next_cursor back as cursor for the next products; it is null at the end. deals is empty when a sale page has no reduced product. Cards show no stock line, delivery, condition or rating: those fields are null. An unknown tab is refused with the list of tabs.

- Site: callitspring.com
- Address: `reduck/callitspring.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callitspring.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callitspring.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the store, by its id from tabs, for example "sale-women-handbags". Omit for the main sale page.
- `sort` (string, optional): The store's sort orders: featured (its default), price low to high, price high to low, newest, name A to Z, best sellers.
- `limit` (integer, optional): Products per call.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first.
- `price_max` (number, optional): Highest price, in Canadian dollars.
- `price_min` (number, optional): Lowest price, in Canadian dollars.
- `refinements` (array, optional): The store's filters, each as id:value taken from refinements of an earlier call, for example "sp.generic_color:Black" or "all_sizes:womens__8". All of them apply together.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required): The currency of every price: CAD.
- `next_cursor` (integer | null, required)
- `refinements` (array, required): The filters the store offers for this sale page.
- `heading` (string | null, optional)

## FAQ

### What does "List Call It Spring deals" do?

List the products Call It Spring's Canadian online store (callitspring.com) sells below their regular price, from the sale pages of its menu: each with its id, handle and URL (which Get Call It Spring product takes), name, sale price and regular price in Canadian dollars, card badge, picture, colour, gender, sizes in stock and description. Without a tab it reads the store's main sale page (women's and men's shoes and bags); tabs lists the sale pages of the menu now (for example sale-women-footwear-boots, sale-men-final-sale), whose id can be passed back as tab. Takes the store's sorts, its filters and a price range. Pass next_cursor back as cursor for the next products; it is null at the end. deals is empty when a sale page has no reduced product. Cards show no stock line, delivery, condition or rating: those fields are null. An unknown tab is refused with the list of tabs.

### How do I automatically list Call It Spring deals on callitspring.com?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/list_deals

### Is there a callitspring.com API to list Call It Spring deals?

You do not need one. "List Call It Spring deals" drives the real callitspring.com pages in a browser, so it works whether or not callitspring.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor, price_max, price_min, refinements.

### What does it return?

It returns tab, url, tabs, deals, total, heading, currency, next_cursor, refinements.

### Do I need to be logged in to callitspring.com?

No. It only uses pages of callitspring.com that are reachable without signing in.

### Does it change anything on callitspring.com, or only read data?

It only reads. It looks things up on callitspring.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callitspring.com/list_deals
