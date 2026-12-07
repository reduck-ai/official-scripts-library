# Remove from Gymshark cart

Automatically remove from Gymshark cart on gymshark.com. Remove one line from the Gymshark bag of this browser, and get what is left.

- Site: gymshark.com
- Address: `reduck/gymshark.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

It works on the Gymshark US store. Give it the line and its check code from List Gymshark cart items. It removes the whole line, whatever its quantity. If the line changed since you listed the bag, or is not there, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gymshark.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gymshark.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line's line_id from List Gymshark cart items.
- `review_hash` (string, required): The line's review_hash from List Gymshark cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_line_id` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Gymshark cart" do?

Remove one line from this browser's Gymshark US (www.gymshark.com) bag, whatever its quantity, by the line_id and review_hash that List Gymshark cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same size, quantity and price): when it changed, or the line is not in the bag, nothing is removed and the run fails with an error.

### How do I automatically remove from Gymshark cart on gymshark.com?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/remove_from_cart

### Is there a gymshark.com API to remove from Gymshark cart?

You do not need one. "Remove from Gymshark cart" drives the real gymshark.com pages in a browser, so it works whether or not gymshark.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_line_id.

### Do I need to be logged in to gymshark.com?

No. It only uses pages of gymshark.com that are reachable without signing in.

### Does it change anything on gymshark.com, or only read data?

It makes changes on gymshark.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gymshark.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gymshark.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gymshark.com/remove_from_cart
