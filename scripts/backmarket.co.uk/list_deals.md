# List Back Market UK deals

Automatically list Back Market UK deals on backmarket.co.uk. Lists the deals of Back Market UK (backmarket.co.uk), from its Good deals page: refurbished products with a price drop, a discount taken off at checkout or a great price, by category and brand tab (iPhone, Samsung, MacBook, iPad, consoles, accessories...). Each deal has its title, variant, condition grade, price in GBP, the coupon with its code and the price after it, the last lowest price and percent of a price drop, the price new, the deal types, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

- Site: backmarket.co.uk
- Address: `reduck/backmarket.co.uk/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs of an earlier call. Omit to get every tab the page shows when it opens.

## Output

- `tab` (string | null, required): The tab that was read, or null for the page as it opens.
- `url` (string, required)
- `tabs` (array, required): The deal tabs of the page, one per category or brand carousel. Pass an id back as tab.
- `deals` (array, required)

## FAQ

### What does "List Back Market UK deals" do?

Lists the deals of Back Market UK (backmarket.co.uk), from its Good deals page: refurbished products with a price drop, a discount taken off at checkout or a great price, by category and brand tab (iPhone, Samsung, MacBook, iPad, consoles, accessories...). Each deal has its title, variant, condition grade, price in GBP, the coupon with its code and the price after it, the last lowest price and percent of a price drop, the price new, the deal types, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

### How do I automatically list Back Market UK deals on backmarket.co.uk?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/list_deals

### Is there a backmarket.co.uk API to list Back Market UK deals?

You do not need one. "List Back Market UK deals" drives the real backmarket.co.uk pages in a browser, so it works whether or not backmarket.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to backmarket.co.uk?

No. It only uses pages of backmarket.co.uk that are reachable without signing in.

### Does it change anything on backmarket.co.uk, or only read data?

It only reads. It looks things up on backmarket.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.co.uk/list_deals
