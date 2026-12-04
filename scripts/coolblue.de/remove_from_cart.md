# Remove from Coolblue Germany cart

Automatically remove from Coolblue Germany cart on coolblue.de. Remove one line from the Coolblue Germany cart of this browser and get what is left in the cart.

- Site: coolblue.de
- Address: `reduck/coolblue.de/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean up a cart on coolblue.de. Get the line id and its check code from the List Coolblue Germany cart items script. If the line changed since you listed it, or it is not in the cart, nothing is removed and the run fails. It removes the line whatever its quantity. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coolblue.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coolblue.de/remove_from_cart
```

## Input

- `line_id` (string, required): The lineId of the line, from List Coolblue Germany cart items.
- `review_hash` (string, required): The review_hash of that line, from List Coolblue Germany cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `removed` (boolean, required)

## FAQ

### What does "Remove from Coolblue Germany cart" do?

Remove one line from the Coolblue Germany (coolblue.de) shopping cart of this browser, whatever its quantity, by its line id and the review_hash that List Coolblue Germany cart items gives for it, and return what is left in the cart. The review_hash makes sure the line is still the one that was reviewed (same product, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error. Works as a guest, with no account.

### How do I automatically remove from Coolblue Germany cart on coolblue.de?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/remove_from_cart

### Is there a coolblue.de API to remove from Coolblue Germany cart?

You do not need one. "Remove from Coolblue Germany cart" drives the real coolblue.de pages in a browser, so it works whether or not coolblue.de offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to coolblue.de?

No. It only uses pages of coolblue.de that are reachable without signing in.

### Does it change anything on coolblue.de, or only read data?

It makes changes on coolblue.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coolblue.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coolblue.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coolblue.de/remove_from_cart
