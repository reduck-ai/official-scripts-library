# List Abt deals

Automatically list Abt deals on abt.com. List the deals Abt (abt.com) shows now, 20 per page in the page's order: its Special Deals page by default, or the deals of one category page such as TV Sales or Appliance Sales. Each deal has its product id and URL, title, brand, Abt model, image, price and the price before the deal with the label the site gives it (for example "Comp. Value"), the deal labels of the tile (for example "Buy More Save More", "Bundle Available"), availability, shipping, review count and category path. Returns the category name and the total count the page states. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A URL that is not a product listing is refused.

- Site: abt.com
- Address: `reduck/abt.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/list_deals
```

## Input

- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first page.
- `category_url` (string, optional): An abt.com category page of deals, as linked from the site's Specials menu, for example https://www.abt.com/TV-Sales/c/2778.html or https://www.abt.com/Appliance-Sales/c/2777.html. Omit for the Special Deals page (https://www.abt.com/Special-Deals/c/2892.html).

## Output

- `url` (string, required): The page read.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass as cursor for the next page; null on the last page.
- `category` (string | null, optional): The name of the deals page or category, as the page titles it.
- `total_results` (integer | null, optional): The number of products the page says the listing has.

## FAQ

### What does "List Abt deals" do?

List the deals Abt (abt.com) shows now, 20 per page in the page's order: its Special Deals page by default, or the deals of one category page such as TV Sales or Appliance Sales. Each deal has its product id and URL, title, brand, Abt model, image, price and the price before the deal with the label the site gives it (for example "Comp. Value"), the deal labels of the tile (for example "Buy More Save More", "Bundle Available"), availability, shipping, review count and category path. Returns the category name and the total count the page states. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A URL that is not a product listing is refused.

### How do I automatically list Abt deals on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/list_deals

### Is there a abt.com API to list Abt deals?

You do not need one. "List Abt deals" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Optional: cursor, category_url.

### What does it return?

It returns url, deals, category, next_cursor, total_results.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/list_deals
