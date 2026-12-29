# List AutoZone deals

Automatically list AutoZone deals on autozone.com. List the products of an AutoZone deals page: clearance by default, or one of the deals the site's deals page links to (for example "Save up to $10 Select Duralast Battery Chargers"), by the id from tabs. Returns the first page of products (up to 24) with price in US dollars, former price when the site shows one, the deal's label, coupon (the offer to pay less, such as "Buy One, Get One 50% Off", and the site's promo code with its condition), refundable core charge, member reward, rating, pickup and delivery lines and the store they are for, plus the total count and every deals page found. Deals change with AutoZone's promotions; a deal page with no product returns an empty list, and a deal id that is gone is refused with the ids there are now.

- Site: autozone.com
- Address: `reduck/autozone.com/list_deals`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs (for example clearance or duralast-battery-charger). Omit for clearance, or the first deals page when the site has no clearance.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `complete` (boolean, required): False when the deals page holds more products than this first page.
- `total_results` (integer | null, required)
- `ships_to` (string | null, optional): The store the page names for pickup and delivery.
- `tab_label` (string | null, optional)

## FAQ

### What does "List AutoZone deals" do?

List the products of an AutoZone deals page: clearance by default, or one of the deals the site's deals page links to (for example "Save up to $10 Select Duralast Battery Chargers"), by the id from tabs. Returns the first page of products (up to 24) with price in US dollars, former price when the site shows one, the deal's label, coupon (the offer to pay less, such as "Buy One, Get One 50% Off", and the site's promo code with its condition), refundable core charge, member reward, rating, pickup and delivery lines and the store they are for, plus the total count and every deals page found. Deals change with AutoZone's promotions; a deal page with no product returns an empty list, and a deal id that is gone is refused with the ids there are now.

### How do I automatically list AutoZone deals on autozone.com?

Ask an AI agent connected to Reduck to run reduck/autozone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/list_deals

### Is there a autozone.com API to list AutoZone deals?

You do not need one. "List AutoZone deals" drives the real autozone.com pages in a browser, so it works whether or not autozone.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, complete, ships_to, tab_label, total_results.

### Do I need to be logged in to autozone.com?

No. It only uses pages of autozone.com that are reachable without signing in.

### Does it change anything on autozone.com, or only read data?

It only reads. It looks things up on autozone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com/list_deals
