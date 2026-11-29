# List the Ulta Beauty cart items

Automatically list the Ulta Beauty cart items on ulta.com. List the items in the Ulta Beauty (ulta.com) bag of this browser, as the site holds it. For each line you get the line id, the product id, the offer id (the sku id of the shade or size), the name with the shade or size, the seller, the quantity, the unit price and the line price in US dollars. You also get the number of units and the value of the items, before shipping and tax. The bag is the guest bag of the browser, so no sign-in is necessary. An empty bag returns an empty list and a count of 0. Saved-for-later items are not included.

- Site: ulta.com
- Address: `reduck/ulta.com/list_cart_items`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ulta.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ulta.com/list_cart_items
```

## Input

It takes no input.

## Output

- `count` (integer, required): Number of units in the bag, all lines together.
- `lines` (array, required)
- `total` (number | null, required): Value of the bag's items in US dollars, before shipping and tax.

## FAQ

### What does "List the Ulta Beauty cart items" do?

List the items in the Ulta Beauty (ulta.com) bag of this browser, as the site holds it. For each line you get the line id, the product id, the offer id (the sku id of the shade or size), the name with the shade or size, the seller, the quantity, the unit price and the line price in US dollars. You also get the number of units and the value of the items, before shipping and tax. The bag is the guest bag of the browser, so no sign-in is necessary. An empty bag returns an empty list and a count of 0. Saved-for-later items are not included.

### How do I automatically list the Ulta Beauty cart items on ulta.com?

Ask an AI agent connected to Reduck to run reduck/ulta.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/list_cart_items

### Is there a ulta.com API to list the Ulta Beauty cart items?

You do not need one. "List the Ulta Beauty cart items" drives the real ulta.com pages in a browser, so it works whether or not ulta.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, lines, total.

### Do I need to be logged in to ulta.com?

No. It only uses pages of ulta.com that are reachable without signing in.

### Does it change anything on ulta.com, or only read data?

It only reads. It looks things up on ulta.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ulta.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ulta.com/list_cart_items
