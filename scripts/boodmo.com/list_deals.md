# List boodmo deals

Automatically list boodmo deals on boodmo.com. List the reduced car parts of boodmo.com, one page of 48 at a time, from its Best Offers catalog, or from its Damaged Parts catalog (parts with a defect or without their packaging, sold below their MRP) with tab. Each part has its id, url, name, brand, masked part number, price in rupees, the struck-through MRP in list_price, the discount as the card writes it, picture, badges and seller. tabs gives the deals catalogs found on the page, with the id to pass as tab. Sort by price, or filter by brand, origin, price range, free delivery and parts fulfilled by boodmo. next_cursor gives the next page, and is null on the last one. A card shows no stock line, and shows a delivery line only when delivery is free. A part whose price is its MRP has a null list_price. boodmo shows no customer reviews of parts, so rating and review_count are null.

- Site: boodmo.com
- Address: `reduck/boodmo.com/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boodmo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boodmo.com/list_deals
```

## Input

- `tab` (string, optional): A deals catalog, by its id from tabs. Default best_offers.
- `sort` (string, optional): The order of the parts.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `origin` (string, optional): Only parts of this origin.
- `brand_id` (integer, optional): Only this part brand, by its id in brands.
- `price_max` (integer, optional): Highest price, in rupees.
- `price_min` (integer, optional): Lowest price, in rupees.
- `free_delivery` (boolean, optional): Only parts with free delivery.
- `fulfilled_by_boodmo` (boolean, optional): Only parts that boodmo stores and packs.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `brands` (array, optional): The part brands on this page, with the id brand_id takes.

## FAQ

### What does "List boodmo deals" do?

List the reduced car parts of boodmo.com, one page of 48 at a time, from its Best Offers catalog, or from its Damaged Parts catalog (parts with a defect or without their packaging, sold below their MRP) with tab. Each part has its id, url, name, brand, masked part number, price in rupees, the struck-through MRP in list_price, the discount as the card writes it, picture, badges and seller. tabs gives the deals catalogs found on the page, with the id to pass as tab. Sort by price, or filter by brand, origin, price range, free delivery and parts fulfilled by boodmo. next_cursor gives the next page, and is null on the last one. A card shows no stock line, and shows a delivery line only when delivery is free. A part whose price is its MRP has a null list_price. boodmo shows no customer reviews of parts, so rating and review_count are null.

### How do I automatically list boodmo deals on boodmo.com?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/list_deals

### Is there a boodmo.com API to list boodmo deals?

You do not need one. "List boodmo deals" drives the real boodmo.com pages in a browser, so it works whether or not boodmo.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, origin, brand_id, price_max, price_min, free_delivery, fulfilled_by_boodmo.

### What does it return?

It returns tab, url, tabs, deals, brands, next_cursor, total_results.

### Do I need to be logged in to boodmo.com?

No. It only uses pages of boodmo.com that are reachable without signing in.

### Does it change anything on boodmo.com, or only read data?

It only reads. It looks things up on boodmo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boodmo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boodmo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boodmo.com/list_deals
