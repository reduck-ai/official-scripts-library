# List Brooks Running deals

Automatically list Brooks Running deals on brooksrunning.com. List the products on sale in the US store of Brooks Running, one page of 24 at a time: each with its link, name, price, price before the discount, discount label (for example 26% off), picture, badge, colors, rating and review count. Without tab, it reads the whole Sale page. tabs gives the sale sections of the store's menu (women's shoes, men's apparel…): pass the id of one as tab to read that section only. The price is the one of the color on sale: another color of the product can cost more. next_cursor gives the next page, and is null on the last one. deals is empty when the section shows no product.

- Site: brooksrunning.com
- Address: `reduck/brooksrunning.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksrunning.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/list_deals
```

## Input

- `tab` (string, optional): A sale section, by its id from tabs, for example sale/womens/shoes. Omit for the whole Sale page.
- `sort` (string, optional): Sort order: relevance-descending (Recommended for you, the default), sort_newArrival-descending (New Arrivals), sort_bestSeller-descending (Best Sellers), turntoAverageRating-descending (Customer Top Rated), price_USD-descending, price_USD-ascending, sort_bestInventory-descending.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `url` (string, required)
- `deals` (array, required)
- `tab` (string, optional)
- `tabs` (array, optional)
- `title` (string | null, optional)
- `ships_to` (string | null, optional)
- `next_cursor` (integer | null, optional)
- `total_results` (integer | null, optional): The count the page shows.

## FAQ

### What does "List Brooks Running deals" do?

List the products on sale in the US store of Brooks Running, one page of 24 at a time: each with its link, name, price, price before the discount, discount label (for example 26% off), picture, badge, colors, rating and review count. Without tab, it reads the whole Sale page. tabs gives the sale sections of the store's menu (women's shoes, men's apparel…): pass the id of one as tab to read that section only. The price is the one of the color on sale: another color of the product can cost more. next_cursor gives the next page, and is null on the last one. deals is empty when the section shows no product.

### How do I automatically list Brooks Running deals on brooksrunning.com?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/list_deals

### Is there a brooksrunning.com API to list Brooks Running deals?

You do not need one. "List Brooks Running deals" drives the real brooksrunning.com pages in a browser, so it works whether or not brooksrunning.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, ships_to, next_cursor, total_results.

### Do I need to be logged in to brooksrunning.com?

No. It only uses pages of brooksrunning.com that are reachable without signing in.

### Does it change anything on brooksrunning.com, or only read data?

It only reads. It looks things up on brooksrunning.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksrunning.com/list_deals
