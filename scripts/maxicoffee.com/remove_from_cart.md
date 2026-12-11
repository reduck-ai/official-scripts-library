# Remove from MaxiCoffee cart

Automatically remove from MaxiCoffee cart on maxicoffee.com. Remove one line from the MaxiCoffee France cart and see what is left.

- Site: maxicoffee.com
- Address: `reduck/maxicoffee.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the line id and check code from List MaxiCoffee cart items. It removes the line only if the product, quantity and price did not change. If they changed, or the line is not in the cart, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/maxicoffee.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line_id of the line, from List MaxiCoffee cart items.
- `review_hash` (string, required): The review_hash of that line, from List MaxiCoffee cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (boolean, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `subtotal` (string | null, optional)

## FAQ

### What does "Remove from MaxiCoffee cart" do?

Remove one line from the MaxiCoffee France (maxicoffee.com) shopping cart of this browser, whatever its quantity, by its line id and the review_hash that List MaxiCoffee cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same product, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from MaxiCoffee cart on maxicoffee.com?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/remove_from_cart

### Is there a maxicoffee.com API to remove from MaxiCoffee cart?

You do not need one. "Remove from MaxiCoffee cart" drives the real maxicoffee.com pages in a browser, so it works whether or not maxicoffee.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, total, removed, currency, subtotal.

### Do I need to be logged in to maxicoffee.com?

No. It only uses pages of maxicoffee.com that are reachable without signing in.

### Does it change anything on maxicoffee.com, or only read data?

It makes changes on maxicoffee.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/maxicoffee.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/maxicoffee.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/maxicoffee.com/remove_from_cart
