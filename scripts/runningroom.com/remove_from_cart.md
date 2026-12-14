# Remove from Running Room cart

Automatically remove from Running Room cart on runningroom.com. Remove one line from this browser's Running Room Canada cart and get what is left.

- Site: runningroom.com
- Address: `reduck/runningroom.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give it the item id and the check code that List Running Room cart items returns for that line. It removes the whole line, whatever its quantity. If the line changed since you listed the cart, or is not there, nothing is removed and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/runningroom.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/runningroom.com/remove_from_cart
```

## Input

- `item_id` (string, required): The line's item_id from List Running Room cart items.
- `review_hash` (string, required): The line's review_hash from List Running Room cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_item_id` (string, required)
- `currency` (string, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Running Room cart" do?

Remove one line from the Running Room Canada (ca.shop.runningroom.com) shopping cart of this browser, whatever its quantity, by its item id and the review_hash that List Running Room cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same SKU, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Running Room cart on runningroom.com?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/remove_from_cart

### Is there a runningroom.com API to remove from Running Room cart?

You do not need one. "Remove from Running Room cart" drives the real runningroom.com pages in a browser, so it works whether or not runningroom.com offers an API for this.

### What information do I need to provide?

Required: item_id, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_item_id.

### Do I need to be logged in to runningroom.com?

No. It only uses pages of runningroom.com that are reachable without signing in.

### Does it change anything on runningroom.com, or only read data?

It makes changes on runningroom.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/runningroom.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/runningroom.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/runningroom.com/remove_from_cart
