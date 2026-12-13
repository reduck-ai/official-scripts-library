# List Nike deals

Automatically list Nike deals on nike.com. List the products of a sale page of Nike.com (US, prices in USD), in Nike's order, 24 at a time. The default is Shop All Sale, the permanent page of reduced products. tabs lists the sale pages that Nike's Sale menu links to now (for example men's shoes or kids' clothing), and tab reads one of them by its id. Each deal has its style-color id and link (Get Nike product takes both), title, subtitle, color, picture, price, price before the discount, discount percentage, badge and offers. An offer is a line such as "Extra 25% off w/ code GIFTS" or "See Price in Bag": it is never taken off the price. Nike also puts products with no reduced price on these pages: their list_price is null. A product in several colorways is listed once, with the colorway its card shows; Get Nike product gives the price of each colorway. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

- Site: nike.com
- Address: `reduck/nike.com/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nike.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nike.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs. Omit for Shop All Sale.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the sale page read.
- `url` (string, required): The sale page read.
- `tabs` (array, required): The sale pages online now: Shop All Sale, then those of Nike's Sale menu, in its order.
- `deals` (array, required): The products of this page, in Nike's order. Empty on a page past the last.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `title` (string | null, optional): The name Nike gives the sale page.
- `total_results` (integer | null, optional): Number of products of the sale page, as Nike counts them: each colorway counts.

## FAQ

### What does "List Nike deals" do?

List the products of a sale page of Nike.com (US, prices in USD), in Nike's order, 24 at a time. The default is Shop All Sale, the permanent page of reduced products. tabs lists the sale pages that Nike's Sale menu links to now (for example men's shoes or kids' clothing), and tab reads one of them by its id. Each deal has its style-color id and link (Get Nike product takes both), title, subtitle, color, picture, price, price before the discount, discount percentage, badge and offers. An offer is a line such as "Extra 25% off w/ code GIFTS" or "See Price in Bag": it is never taken off the price. Nike also puts products with no reduced price on these pages: their list_price is null. A product in several colorways is listed once, with the colorway its card shows; Get Nike product gives the price of each colorway. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab is refused with the list of the ones online.

### How do I automatically list Nike deals on nike.com?

Ask an AI agent connected to Reduck to run reduck/nike.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nike.com/list_deals

### Is there a nike.com API to list Nike deals?

You do not need one. "List Nike deals" drives the real nike.com pages in a browser, so it works whether or not nike.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to nike.com?

No. It only uses pages of nike.com that are reachable without signing in.

### Does it change anything on nike.com, or only read data?

It only reads. It looks things up on nike.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nike.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nike.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nike.com/list_deals
