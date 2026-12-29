# List Back Market US deals

Automatically list Back Market US deals on backmarket.com. Lists the deals of Back Market US (backmarket.com/en-us), from its Great deals page: refurbished products with a price drop, a discount taken off at checkout or a great price, by category and brand tab (iPhone, Samsung, MacBook, iPad, Apple Watch, consoles, accessories...). Each deal has its title, variant, condition grade, refurbished price, the coupon with its code and the price after it, the last lowest price and percent of a price drop, the price new, the deal types, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

- Site: backmarket.com
- Address: `reduck/backmarket.com/list_deals`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs of an earlier call (for example the Samsung tab of the smartphone deals). Omit to get every tab the page shows when it opens.

## Output

- `tab` (string | null, required): The tab that was read, or null for the page as it opens.
- `url` (string, required): The deals page that was read.
- `tabs` (array, required): The deal tabs of the page, one per category or brand carousel. Pass an id back as tab.
- `deals` (array, required)

## FAQ

### What does "List Back Market US deals" do?

Lists the deals of Back Market US (backmarket.com/en-us), from its Great deals page: refurbished products with a price drop, a discount taken off at checkout or a great price, by category and brand tab (iPhone, Samsung, MacBook, iPad, Apple Watch, consoles, accessories...). Each deal has its title, variant, condition grade, refurbished price, the coupon with its code and the price after it, the last lowest price and percent of a price drop, the price new, the deal types, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

### How do I automatically list Back Market US deals on backmarket.com?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_deals

### Is there a backmarket.com API to list Back Market US deals?

You do not need one. "List Back Market US deals" drives the real backmarket.com pages in a browser, so it works whether or not backmarket.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to backmarket.com?

No. It only uses pages of backmarket.com that are reachable without signing in.

### Does it change anything on backmarket.com, or only read data?

It only reads. It looks things up on backmarket.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.com/list_deals
