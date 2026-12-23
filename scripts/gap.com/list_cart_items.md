# List the items in the Gap cart

Automatically list the items in the Gap cart on gap.com. Get the lines of the Gap US shopping bag in this browser, with prices in US dollars and the estimated total.

- Site: gap.com
- Address: `reduck/gap.com/list_cart_items`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before you change it or check out. For each line you get the line id, product id, name, quantity, unit price and line price after Gap's offers, plus the unit count and the estimated total before tax and shipping. Gap can show units of one size on several lines. No account is needed, because it reads the guest bag of the browser.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gap.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gap.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Estimated total in US dollars, before tax and shipping.

## FAQ

### What does "List the items in the Gap cart" do?

List the items in the Gap US (gap.com) shopping bag of this browser, as the site holds it. For each line: its line id (to pass to Remove a product from the Gap cart), product id, offer id (the sku), name, seller, quantity, unit price and line price in US dollars after the offers Gap applies in the bag. Gap can show units of one size on several lines, for example when an offer prices them differently. Also returns the number of units and the estimated total, before tax and shipping. The bag is the guest bag of the browser, so no sign-in is needed. An empty bag returns an empty list and a zero count.

### How do I automatically list the items in the Gap cart on gap.com?

Ask an AI agent connected to Reduck to run reduck/gap.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/list_cart_items

### Is there a gap.com API to list the items in the Gap cart?

You do not need one. "List the items in the Gap cart" drives the real gap.com pages in a browser, so it works whether or not gap.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to gap.com?

No. It only uses pages of gap.com that are reachable without signing in.

### Does it change anything on gap.com, or only read data?

It only reads. It looks things up on gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gap.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gap.com/list_cart_items
