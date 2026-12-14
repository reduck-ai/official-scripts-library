# List Reebelo US deals

Automatically list Reebelo US deals on reebelo.com. List the deals of Reebelo US (reebelo.com, refurbished tech), from its Hot Deals page, one page of 28 at a time: each deal's SKU id, title, URL, image, brand, category, price and the struck-through price of a new item with its label, the discount as the page writes it (for example -73%), the badge (for example Flash Sale), stock and seller. Optional: a category by its id from tabs, brands by their ids from brands, a price range in US dollars and a sort. Returns the tabs and brands of the page with their offer counts, the total number of deals, and next_page, null on the last page. A deal without a struck-through price has list_price null. Page 1 also returns the featured deals shown above the grid.

- Site: reebelo.com
- Address: `reduck/reebelo.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_deals
```

## Input

- `tab` (string, optional): A category of the deals page, by its id from tabs (for example cat-merms4a66PAptGqM67t4cDG for Smartphones). Omit for all deals.
- `page` (integer, optional): Page of 28 deals; pass next_page of the previous call.
- `sort` (string, optional): The sort of the page. Omit for the default (Best Selling).
- `brands` (array, optional): Brand ids from brands of an earlier call (for example brd-merms4aeBz6hYtWCral7Vps). Several brands are combined as the page does.
- `maxPrice` (number, optional): Maximum price in US dollars. Reebelo applies it to the price before its buyer protection fee, so a shown price can be a few dollars above the range.
- `minPrice` (number, optional): Minimum price in US dollars. Reebelo applies it to the price before its buyer protection fee, so a shown price can be a few dollars above the range.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): Number of deals for this view, on all pages.
- `next_page` (integer | null, required): Pass as page for the next page; null on the last page.
- `tab` (string | null, optional)
- `page` (integer, optional)
- `brands` (array, optional)
- `featured` (array, optional): The deals the page shows above the grid, on page 1 only.
- `price_range` (object | null, optional)

## FAQ

### What does "List Reebelo US deals" do?

List the deals of Reebelo US (reebelo.com, refurbished tech), from its Hot Deals page, one page of 28 at a time: each deal's SKU id, title, URL, image, brand, category, price and the struck-through price of a new item with its label, the discount as the page writes it (for example -73%), the badge (for example Flash Sale), stock and seller. Optional: a category by its id from tabs, brands by their ids from brands, a price range in US dollars and a sort. Returns the tabs and brands of the page with their offer counts, the total number of deals, and next_page, null on the last page. A deal without a struck-through price has list_price null. Page 1 also returns the featured deals shown above the grid.

### How do I automatically list Reebelo US deals on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_deals

### Is there a reebelo.com API to list Reebelo US deals?

You do not need one. "List Reebelo US deals" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, brands, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, total, brands, featured, next_page, price_range.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It only reads. It looks things up on reebelo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/list_deals
