# Remove from Allbirds cart

Automatically remove from Allbirds cart on allbirds.com. Remove one line from the Allbirds cart of this browser, and get what is left.

- Site: allbirds.com
- Address: `reduck/allbirds.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the line and its check code from List Allbirds cart items. It removes the whole line, whatever its quantity. If the line changed since you listed the cart, or is not there, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allbirds.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allbirds.com/remove_from_cart
```

## Input

- `line_key` (string, required): The line's line_key from List Allbirds cart items.
- `review_hash` (string, required): The line's review_hash from List Allbirds cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_line_key` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Allbirds cart" do?

Remove one line from this browser's Allbirds (allbirds.com) cart, whatever its quantity, by the line_key and review_hash that List Allbirds cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Allbirds cart on allbirds.com?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/remove_from_cart

### Is there a allbirds.com API to remove from Allbirds cart?

You do not need one. "Remove from Allbirds cart" drives the real allbirds.com pages in a browser, so it works whether or not allbirds.com offers an API for this.

### What information do I need to provide?

Required: line_key, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_line_key.

### Do I need to be logged in to allbirds.com?

No. It only uses pages of allbirds.com that are reachable without signing in.

### Does it change anything on allbirds.com, or only read data?

It makes changes on allbirds.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allbirds.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allbirds.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allbirds.com/remove_from_cart
