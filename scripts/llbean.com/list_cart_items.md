# List the items in the L.L.Bean cart

Automatically list the items in the L.L.Bean cart on llbean.com. See what is in the L.L.Bean shopping bag of this browser, with prices in US dollars and the merchandise total.

- Site: llbean.com
- Address: `reduck/llbean.com/list_cart_items`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check the bag before you add or remove items. For each line you get the product, the quantity, the unit price and the line price, plus the number of units and the total before shipping and tax. Saved for later items are not included. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/llbean.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/llbean.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Merchandise total in US dollars, before shipping and tax.

## FAQ

### What does "List the items in the L.L.Bean cart" do?

List the items in the L.L.Bean (llbean.com, US) shopping bag of this browser, as the site holds it: for each line its line id, product id, offer id (the sku), name, seller (always L.L.Bean), quantity, unit price and line price in US dollars, plus the number of units and the merchandise total before shipping and tax. The bag is the guest bag of the browser, so no sign-in is needed. Saved for later items are not included. An empty bag returns an empty list, a zero count and a zero total.

### How do I automatically list the items in the L.L.Bean cart on llbean.com?

Ask an AI agent connected to Reduck to run reduck/llbean.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/llbean.com/list_cart_items

### Is there a llbean.com API to list the items in the L.L.Bean cart?

You do not need one. "List the items in the L.L.Bean cart" drives the real llbean.com pages in a browser, so it works whether or not llbean.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to llbean.com?

No. It only uses pages of llbean.com that are reachable without signing in.

### Does it change anything on llbean.com, or only read data?

It only reads. It looks things up on llbean.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/llbean.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/llbean.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/llbean.com/list_cart_items
