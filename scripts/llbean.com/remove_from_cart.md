# Remove a product from the L.L.Bean cart

Automatically remove a product from the L.L.Bean cart on llbean.com. Remove one line from your L.L.Bean bag and get the bag as it is after, in US dollars.

- Site: llbean.com
- Address: `reduck/llbean.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the line id from List the items in the L.L.Bean cart. It removes the line whatever its quantity. If the bag has no such line, nothing changes and the result says so. It removes the line from the bag of this browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/llbean.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/llbean.com/remove_from_cart
```

## Input

- `lineId` (string, required): Id of the line to remove, from List the items in the L.L.Bean cart.

## Output

- `count` (integer, required): Number of units in the bag.
- `lines` (array, required)
- `total` (number | null, required): Merchandise total in US dollars, before shipping and tax.
- `removed` (boolean, required): True when the line was removed; false when no line matched.

## FAQ

### What does "Remove a product from the L.L.Bean cart" do?

Remove one line from the L.L.Bean (llbean.com, US) shopping bag of this browser and return the bag as the site holds it afterwards. Give the lineId of the line, from List the items in the L.L.Bean cart. Removes the line whatever its quantity. Returns removed (true when the line was removed, false when the bag has no such line, and then nothing is changed), the number of units, the merchandise total before shipping and tax, and each line left with its line id, product id, offer id, name, seller, quantity, unit price and line price in US dollars. Works as a guest, with no account.

### How do I automatically remove a product from the L.L.Bean cart on llbean.com?

Ask an AI agent connected to Reduck to run reduck/llbean.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/llbean.com/remove_from_cart

### Is there a llbean.com API to remove a product from the L.L.Bean cart?

You do not need one. "Remove a product from the L.L.Bean cart" drives the real llbean.com pages in a browser, so it works whether or not llbean.com offers an API for this.

### What information do I need to provide?

Required: lineId.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to llbean.com?

No. It only uses pages of llbean.com that are reachable without signing in.

### Does it change anything on llbean.com, or only read data?

It makes changes on llbean.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/llbean.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/llbean.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/llbean.com/remove_from_cart
