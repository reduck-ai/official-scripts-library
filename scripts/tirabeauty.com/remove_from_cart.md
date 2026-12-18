# Remove a product from the Tira cart

Automatically remove a product from the Tira cart on tirabeauty.com. Remove one line from the Tira cart of this browser and get the cart after the removal.

- Site: tirabeauty.com
- Address: `reduck/tirabeauty.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up a cart on the Tira beauty store in India. Get the line's id from the List the items in the Tira cart script. It removes the line whatever its quantity. If the cart has no such line, nothing changes and the result says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tirabeauty.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/remove_from_cart
```

## Input

- `lineId` (string, required): Id of the line to remove, from List the items in the Tira cart.

## Output

- `count` (integer, required): The number of items in the cart after the removal.
- `lines` (array, required)
- `total` (number | null, required): The cart total in Indian rupees, after discounts.
- `removed` (boolean, required): False when the cart had no such line.

## FAQ

### What does "Remove a product from the Tira cart" do?

Remove one line from the Tira (tirabeauty.com, India) cart of this browser, as the cart page's remove button does, whatever the quantity. Give the lineId of the line, from List the items in the Tira cart. Gives the cart after the removal and removed: true, or removed: false when the cart has no such line, and then nothing is changed. Works as a guest, with no account.

### How do I automatically remove a product from the Tira cart on tirabeauty.com?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/remove_from_cart

### Is there a tirabeauty.com API to remove a product from the Tira cart?

You do not need one. "Remove a product from the Tira cart" drives the real tirabeauty.com pages in a browser, so it works whether or not tirabeauty.com offers an API for this.

### What information do I need to provide?

Required: lineId.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to tirabeauty.com?

No. It only uses pages of tirabeauty.com that are reachable without signing in.

### Does it change anything on tirabeauty.com, or only read data?

It makes changes on tirabeauty.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tirabeauty.com/remove_from_cart
