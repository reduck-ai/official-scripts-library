# Remove a product from the Ulta Beauty cart

Automatically remove a product from the Ulta Beauty cart on ulta.com. Remove a shade or size from the Ulta Beauty (ulta.com) bag of this browser by its sku id (the offerId of List the Ulta Beauty cart items), whatever its quantity, and return the bag after the removal: each line with its line id, product id, offer id, name, seller, quantity, unit price and line price in US dollars, plus the number of units and the value of the items. When the sku is on more than one line (shipping and pickup), every line of it is removed. A sku that is not in the bag gives removed false, and nothing is changed.

- Site: ulta.com
- Address: `reduck/ulta.com/remove_from_cart`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ulta.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ulta.com/remove_from_cart
```

## Input

- `sku_id` (string, required): Sku id of the line to remove (offerId of List the Ulta Beauty cart items).

## Output

- `name` (string | null, required)
- `count` (integer, required): Number of units in the bag, all lines together.
- `lines` (array, required)
- `total` (number | null, required): Value of the bag's items in US dollars, before shipping and tax.
- `offerId` (string, required)
- `removed` (boolean, required): False when the sku was not in the bag: nothing was changed.
- `productId` (string | null, required)

## FAQ

### What does "Remove a product from the Ulta Beauty cart" do?

Remove a shade or size from the Ulta Beauty (ulta.com) bag of this browser by its sku id (the offerId of List the Ulta Beauty cart items), whatever its quantity, and return the bag after the removal: each line with its line id, product id, offer id, name, seller, quantity, unit price and line price in US dollars, plus the number of units and the value of the items. When the sku is on more than one line (shipping and pickup), every line of it is removed. A sku that is not in the bag gives removed false, and nothing is changed.

### How do I automatically remove a product from the Ulta Beauty cart on ulta.com?

Ask an AI agent connected to Reduck to run reduck/ulta.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/remove_from_cart

### Is there a ulta.com API to remove a product from the Ulta Beauty cart?

You do not need one. "Remove a product from the Ulta Beauty cart" drives the real ulta.com pages in a browser, so it works whether or not ulta.com offers an API for this.

### What information do I need to provide?

Required: sku_id.

### What does it return?

It returns name, count, lines, total, offerId, removed, productId.

### Do I need to be logged in to ulta.com?

No. It only uses pages of ulta.com that are reachable without signing in.

### Does it change anything on ulta.com, or only read data?

It makes changes on ulta.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ulta.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ulta.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ulta.com/remove_from_cart
