# Remove from Bombas cart

Automatically remove from Bombas cart on bombas.com. Remove one line from the Bombas cart of this browser, and get what is left.

- Site: bombas.com
- Address: `reduck/bombas.com/remove_from_cart`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

Give it the line and its check code from List Bombas cart items. It removes the whole line, whatever its quantity. If the line changed since you listed the cart, or is not there, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bombas.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bombas.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line's line_id from List Bombas cart items.
- `review_hash` (string, required): The line's review_hash from List Bombas cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_line_id` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Bombas cart" do?

Remove one line from this browser's Bombas (bombas.com) cart, whatever its quantity, by the line_id and review_hash that List Bombas cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Bombas cart on bombas.com?

Ask an AI agent connected to Reduck to run reduck/bombas.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/remove_from_cart

### Is there a bombas.com API to remove from Bombas cart?

You do not need one. "Remove from Bombas cart" drives the real bombas.com pages in a browser, so it works whether or not bombas.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_line_id.

### Do I need to be logged in to bombas.com?

No. It only uses pages of bombas.com that are reachable without signing in.

### Does it change anything on bombas.com, or only read data?

It makes changes on bombas.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bombas.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bombas.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bombas.com/remove_from_cart
