# List Brick Owl deals

Automatically list Brick Owl deals on brickowl.com. List the LEGO lots that a store of the Brick Owl marketplace has on sale, 60 a page. Brick Owl has no deals page for the whole marketplace: each store marks its own lots down, by a percentage. Give a store as tab, by an id from tabs (the popular stores of the shopper's country) or the first part of any store's address (firestarbricks for firestarbricks.brickowl.com). Without tab, it reads the first popular store that has a sale. Each deal gives its name, store page, sale price, stock, condition and picture. The site shows the sale price only, never the price before it, so list_price is null; discounts lists the store's sale percentages, and discount keeps the lots at one of them. deals is empty when the store has no sale today. has_next_page says when to stop.

- Site: brickowl.com
- Address: `reduck/brickowl.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brickowl.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brickowl.com/list_deals
```

## Input

- `tab` (string, optional): The store to read, by its id from tabs, or the first part of any Brick Owl store's address. Omit for the first popular store that has a sale.
- `page` (integer, optional): Result page, 60 lots a page.
- `sort` (string, optional): The store's sort: default, name, id_number (ID), first_available, in_inventories, quantity, price (lowest first), created (added).
- `discount` (integer, optional): Keep only the lots at this sale percentage, taken from the ids of discounts (20 for "20%"). Omit for every lot on sale.

## Output

- `tab` (string | null, required): The id of the store read. Null when no tab was given and none of the popular stores read has a sale.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array | null, required): The popular stores of the shopper's country, as Brick Owl's stores page lists them. A store of this list can have no sale today. Null when the tab arg is given: the list is then not read.
- `deals` (array, required)
- `store` (string | null, required)
- `discounts` (array, required): The sale percentages of the store, with the number of items at each, as its sale filter lists them.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of lots on sale that the page states.

## FAQ

### What does "List Brick Owl deals" do?

List the LEGO lots that a store of the Brick Owl marketplace has on sale, 60 a page. Brick Owl has no deals page for the whole marketplace: each store marks its own lots down, by a percentage. Give a store as tab, by an id from tabs (the popular stores of the shopper's country) or the first part of any store's address (firestarbricks for firestarbricks.brickowl.com). Without tab, it reads the first popular store that has a sale. Each deal gives its name, store page, sale price, stock, condition and picture. The site shows the sale price only, never the price before it, so list_price is null; discounts lists the store's sale percentages, and discount keeps the lots at one of them. deals is empty when the store has no sale today. has_next_page says when to stop.

### How do I automatically list Brick Owl deals on brickowl.com?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/list_deals

### Is there a brickowl.com API to list Brick Owl deals?

You do not need one. "List Brick Owl deals" drives the real brickowl.com pages in a browser, so it works whether or not brickowl.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, discount.

### What does it return?

It returns tab, url, page, tabs, deals, store, discounts, has_next_page, total_results.

### Do I need to be logged in to brickowl.com?

No. It only uses pages of brickowl.com that are reachable without signing in.

### Does it change anything on brickowl.com, or only read data?

It only reads. It looks things up on brickowl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brickowl.com/list_deals
