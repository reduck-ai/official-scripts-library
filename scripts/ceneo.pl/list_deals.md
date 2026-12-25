# List Ceneo.pl deals

Automatically list Ceneo.pl deals on ceneo.pl. List the super prices (Superceny) of the Ceneo.pl price comparison (Poland): the products whose lowest price is now below that of the last 30 days, 30 a page, across all categories or in one. For each: the product id (the input of get-offers), name, link, picture, price in złoty, the lowest price of the last 30 days, the drop in percent, the number of shops, user rating and review count, free delivery label, and characteristics. A sponsored deal is the offer of one shop, marked, with that shop, its link and its own lowest price of the last 30 days. tabs gives the categories that have deals: pass an id back as tab to read that category and get its subcategories. Optional: search words, price range and the site's sort order. A category with no deal, or a page past the last one, returns an empty list.

- Site: ceneo.pl
- Address: `reduck/ceneo.pl/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ceneo.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/list_deals
```

## Input

- `tab` (string, optional): A category, by its id from tabs (for example Komputery). Omit for the deals of all categories.
- `page` (integer, optional): Page of the deals, 30 a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the site offers it.
- `query` (string, optional): Only the deals that match these search words.
- `price_max` (integer | null, optional): Highest price, in złoty.
- `price_min` (integer | null, optional): Lowest price, in złoty.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The categories the page proposes. Pass an id as tab.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional): The category of the deals. Null for all categories.
- `page_count` (integer, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Ceneo.pl deals" do?

List the super prices (Superceny) of the Ceneo.pl price comparison (Poland): the products whose lowest price is now below that of the last 30 days, 30 a page, across all categories or in one. For each: the product id (the input of get-offers), name, link, picture, price in złoty, the lowest price of the last 30 days, the drop in percent, the number of shops, user rating and review count, free delivery label, and characteristics. A sponsored deal is the offer of one shop, marked, with that shop, its link and its own lowest price of the last 30 days. tabs gives the categories that have deals: pass an id back as tab to read that category and get its subcategories. Optional: search words, price range and the site's sort order. A category with no deal, or a page past the last one, returns an empty list.

### How do I automatically list Ceneo.pl deals on ceneo.pl?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/list_deals

### Is there a ceneo.pl API to list Ceneo.pl deals?

You do not need one. "List Ceneo.pl deals" drives the real ceneo.pl pages in a browser, so it works whether or not ceneo.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, query, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, page_count, has_next_page, total_results.

### Do I need to be logged in to ceneo.pl?

No. It only uses pages of ceneo.pl that are reachable without signing in.

### Does it change anything on ceneo.pl, or only read data?

It only reads. It looks things up on ceneo.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ceneo.pl/list_deals
