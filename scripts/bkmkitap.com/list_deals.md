# List bkmkitap.com deals

Automatically list bkmkitap.com deals on bkmkitap.com. List the reduced products of bkmkitap.com, a Turkish shop of books, stationery and toys, 12 at a time: name, link, price and price before the discount in Turkish lira, discount in percent, picture, author, publisher and rating. By default it reads the shop's whole campaigns section ("Kampanyalarımız"). tab reads one campaign instead, by its id from tabs, which lists the campaigns of the shop's campaign page, such as the discount favourites of the month or the reduced books of one publisher. Optional: the shop's sort orders, and only the products in stock. Pass next_cursor back as cursor for the next page; it is null on the last one. A campaign can hold a product with no discount of its own: its list_price and discount_percent are null. availability is "Tükendi" for a product that is sold out. The cards show no number of reviews, no delivery and no condition: these fields are null.

- Site: bkmkitap.com
- Address: `reduck/bkmkitap.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bkmkitap.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/list_deals
```

## Input

- `tab` (string, optional): A campaign, by its id from tabs, for example ayin-indirim-favorileri. Omit for the whole campaigns section.
- `sort` (string, optional): The shop's sort orders. Omit for its default order.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `in_stock` (boolean, optional): True keeps only the products in stock.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The campaigns the shop shows now. A campaign can hold no product.
- `deals` (array, required)
- `currency` (string, required): ISO 4217 code of every price.
- `next_cursor` (integer | null, required)
- `total_products` (integer | null, required): The number of products the campaign counts, reduced or not. Null when the page shows none.

## FAQ

### What does "List bkmkitap.com deals" do?

List the reduced products of bkmkitap.com, a Turkish shop of books, stationery and toys, 12 at a time: name, link, price and price before the discount in Turkish lira, discount in percent, picture, author, publisher and rating. By default it reads the shop's whole campaigns section ("Kampanyalarımız"). tab reads one campaign instead, by its id from tabs, which lists the campaigns of the shop's campaign page, such as the discount favourites of the month or the reduced books of one publisher. Optional: the shop's sort orders, and only the products in stock. Pass next_cursor back as cursor for the next page; it is null on the last one. A campaign can hold a product with no discount of its own: its list_price and discount_percent are null. availability is "Tükendi" for a product that is sold out. The cards show no number of reviews, no delivery and no condition: these fields are null.

### How do I automatically list bkmkitap.com deals on bkmkitap.com?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/list_deals

### Is there a bkmkitap.com API to list bkmkitap.com deals?

You do not need one. "List bkmkitap.com deals" drives the real bkmkitap.com pages in a browser, so it works whether or not bkmkitap.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, in_stock.

### What does it return?

It returns tab, url, tabs, deals, currency, next_cursor, total_products.

### Do I need to be logged in to bkmkitap.com?

No. It only uses pages of bkmkitap.com that are reachable without signing in.

### Does it change anything on bkmkitap.com, or only read data?

It only reads. It looks things up on bkmkitap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bkmkitap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bkmkitap.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bkmkitap.com/list_deals
