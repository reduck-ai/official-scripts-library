# Remove from SKIMS cart

Automatically remove from SKIMS cart on skims.com. Remove one line from the SKIMS cart of this browser, and get what is left.

- Site: skims.com
- Address: `reduck/skims.com/remove_from_cart`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

It works on the SKIMS US store. Give it the line and its check code from List SKIMS cart items. It removes the whole line, whatever its quantity. If the line changed since you listed the cart, or is not there, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skims.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skims.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line's line_id from List SKIMS cart items.
- `review_hash` (string, required): The line's review_hash from List SKIMS cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_line_id` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from SKIMS cart" do?

Remove one line from this browser's SKIMS US (skims.com) cart, whatever its quantity, by the line_id and review_hash that List SKIMS cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from SKIMS cart on skims.com?

Ask an AI agent connected to Reduck to run reduck/skims.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/remove_from_cart

### Is there a skims.com API to remove from SKIMS cart?

You do not need one. "Remove from SKIMS cart" drives the real skims.com pages in a browser, so it works whether or not skims.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_line_id.

### Do I need to be logged in to skims.com?

No. It only uses pages of skims.com that are reachable without signing in.

### Does it change anything on skims.com, or only read data?

It makes changes on skims.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skims.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skims.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skims.com/remove_from_cart
