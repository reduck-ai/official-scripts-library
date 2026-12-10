# List Back Market Germany deals

Automatically list Back Market Germany deals on backmarket.de. Lists the deals of Back Market Germany (backmarket.de), from its Top-Angebote page: refurbished products with a price drop, a December or seasonal deal with an amount taken off at checkout, or a great price, by campaign, category and brand tab (Google Pixel, iPhone, Samsung, MacBook, iPad, Apple Watch, consoles, home appliances, accessories...). Each deal has its title, variant, condition grade, refurbished price in EUR, the last lowest price and percent of a price drop, the checkout discount with its code and the price after it, the price new, the deal types, badges, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

- Site: backmarket.de
- Address: `reduck/backmarket.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs of an earlier call (for example the Samsung tab of the smartphone deals). Omit to get every tab the page shows when it opens.

## Output

- `tab` (string | null, required): The tab that was read, or null for the page as it opens.
- `url` (string, required): The deals page that was read.
- `tabs` (array, required): The deal tabs of the page, one per campaign, category or brand carousel. Pass an id back as tab.
- `deals` (array, required)

## FAQ

### What does "List Back Market Germany deals" do?

Lists the deals of Back Market Germany (backmarket.de), from its Top-Angebote page: refurbished products with a price drop, a December or seasonal deal with an amount taken off at checkout, or a great price, by campaign, category and brand tab (Google Pixel, iPhone, Samsung, MacBook, iPad, Apple Watch, consoles, home appliances, accessories...). Each deal has its title, variant, condition grade, refurbished price in EUR, the last lowest price and percent of a price drop, the checkout discount with its code and the price after it, the price new, the deal types, badges, rating, review count, stock, image and URL. Without tab, returns the deals of every tab the page shows when it opens; pass an id from tabs to read one tab only. The tabs and their products change with the site's campaigns; a tab with no deal returns deals empty.

### How do I automatically list Back Market Germany deals on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_deals

### Is there a backmarket.de API to list Back Market Germany deals?

You do not need one. "List Back Market Germany deals" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It only reads. It looks things up on backmarket.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/list_deals
