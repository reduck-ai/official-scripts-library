# List Bloomingdale's deals

Automatically list Bloomingdale's deals on bloomingdales.com. List the products on sale at Bloomingdales.com, one page at a time: by default its Sale page, or one deals place of its Sale menu (The Designer Sale, New Markdowns, All Clearance, Women, Shoes, Home…) by the id from tabs. Each deal gives its id, name, brand, link, sale price and regular or original price in US dollars, the prices as Bloomingdale's writes them, the percent off, when the sale ends, badges, rating, review count and pictures. Also returns tabs: every place of the Sale menu with its id and the group it sits in. A card shows no stock or delivery line: Get Bloomingdale's product gives them. A place with no deal today returns an empty list. A page past the last returns an empty list. A tab that is not in the Sale menu is refused with the list of tabs. Bloomingdale's serves browsers in the United States: callers must run it there. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: bloomingdales.com
- Address: `reduck/bloomingdales.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bloomingdales.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs (a place of the Sale menu, e.g. 6466 for Home). Omit for the Sale page itself.
- `page` (integer, optional): Page of deals, 1 for the first.
- `sort` (string, optional): The order of the deals, as the page's sort menu offers it: ORIGINAL (Featured, the default), NEW_ITEMS, BEST_SELLERS, TOP_RATED, PRICE_HIGH_TO_LOW, PRICE_LOW_TO_HIGH.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `sort` (string, optional)
- `currency` (string, optional)
- `tab_name` (string | null, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Bloomingdale's deals" do?

List the products on sale at Bloomingdales.com, one page at a time: by default its Sale page, or one deals place of its Sale menu (The Designer Sale, New Markdowns, All Clearance, Women, Shoes, Home…) by the id from tabs. Each deal gives its id, name, brand, link, sale price and regular or original price in US dollars, the prices as Bloomingdale's writes them, the percent off, when the sale ends, badges, rating, review count and pictures. Also returns tabs: every place of the Sale menu with its id and the group it sits in. A card shows no stock or delivery line: Get Bloomingdale's product gives them. A place with no deal today returns an empty list. A page past the last returns an empty list. A tab that is not in the Sale menu is refused with the list of tabs. Bloomingdale's serves browsers in the United States: callers must run it there. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list Bloomingdale's deals on bloomingdales.com?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/list_deals

### Is there a bloomingdales.com API to list Bloomingdale's deals?

You do not need one. "List Bloomingdale's deals" drives the real bloomingdales.com pages in a browser, so it works whether or not bloomingdales.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, sort, tabs, deals, currency, tab_name, total_pages, has_next_page, total_results.

### Do I need to be logged in to bloomingdales.com?

No. It only uses pages of bloomingdales.com that are reachable without signing in.

### Does it change anything on bloomingdales.com, or only read data?

It only reads. It looks things up on bloomingdales.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bloomingdales.com/list_deals
