# Search Brick Owl catalog

Automatically search Brick Owl catalog on brickowl.com. Search the Brick Owl LEGO marketplace catalog (sets, parts, minifigures, gear, instructions) by free text, with its sort order, its in-stock filter and paging (60 items a page). Each item gives its name, its catalog page URL (which Get Brick Owl product takes), its Brick Owl id, its picture and its "From" price: the lowest price the marketplace's stores ask for it, in the currency the site shows for the shopper's country. price is null for an item no store sells. An empty list means Brick Owl found nothing. has_next_page says when to stop.

- Site: brickowl.com
- Address: `reduck/brickowl.com/search-products`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brickowl.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brickowl.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "millennium falcon" or a set number such as 75257.
- `page` (integer, optional): Result page, 60 items a page.
- `sort` (string, optional): Brick Owl's sort: default, name, bestselling, id_number (ID), in_stock (quantity), first_available, in_inventories, in_wishlists, created (added), image (new image).
- `country` (string, optional): The shopper's country, as an ISO code (GB), set as Brick Owl's Regional Settings picker does: the From prices are then those for that country. Without it, the site picks the country from the browser's address.
- `in_stock` (boolean, optional): Keep only the items that some store has in stock.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required): ISO 4217 code of every price of the page, as the site shows it. Null when no item shows a price.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page states ("1 to 60 of 159" is 159, "21 Items" is 21). Null when it states none.

## FAQ

### What does "Search Brick Owl catalog" do?

Search the Brick Owl LEGO marketplace catalog (sets, parts, minifigures, gear, instructions) by free text, with its sort order, its in-stock filter and paging (60 items a page). Each item gives its name, its catalog page URL (which Get Brick Owl product takes), its Brick Owl id, its picture and its "From" price: the lowest price the marketplace's stores ask for it, in the currency the site shows for the shopper's country. price is null for an item no store sells. An empty list means Brick Owl found nothing. has_next_page says when to stop.

### How do I automatically search Brick Owl catalog on brickowl.com?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/search-products

### Is there a brickowl.com API to search Brick Owl catalog?

You do not need one. "Search Brick Owl catalog" drives the real brickowl.com pages in a browser, so it works whether or not brickowl.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, in_stock.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to brickowl.com?

No. It only uses pages of brickowl.com that are reachable without signing in.

### Does it change anything on brickowl.com, or only read data?

It only reads. It looks things up on brickowl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brickowl.com/search-products
