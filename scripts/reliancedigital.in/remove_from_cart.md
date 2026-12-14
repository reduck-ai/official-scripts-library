# Remove from Reliance Digital cart

Automatically remove from Reliance Digital cart on reliancedigital.in. Remove one line from your Reliance Digital cart and get the cart that is left.

- Site: reliancedigital.in
- Address: `reduck/reliancedigital.in/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it after List Reliance Digital cart items, with the item, its size and the check code it gives for the line. It removes the whole line, whatever its quantity. If the line changed since you read it, or is not in the cart, it removes nothing and fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reliancedigital.in/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/remove_from_cart
```

## Input

- `size` (string, required): The line's size from List Reliance Digital cart items.
- `item_id` (integer, required): The line's item_id from List Reliance Digital cart items.
- `review_hash` (string, required): The line's review_hash from List Reliance Digital cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed_item_id` (integer, required)
- `total` (number | null, optional)
- `currency` (string, optional)
- `delivery` (number | null, optional)
- `subtotal` (number, optional)

## FAQ

### What does "Remove from Reliance Digital cart" do?

Remove one line from the Reliance Digital (reliancedigital.in, India) shopping cart of this browser, whatever its quantity, by its item id and size and the review_hash that List Reliance Digital cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same item, size, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Reliance Digital cart on reliancedigital.in?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/remove_from_cart

### Is there a reliancedigital.in API to remove from Reliance Digital cart?

You do not need one. "Remove from Reliance Digital cart" drives the real reliancedigital.in pages in a browser, so it works whether or not reliancedigital.in offers an API for this.

### What information do I need to provide?

Required: item_id, size, review_hash.

### What does it return?

It returns count, lines, total, currency, delivery, subtotal, removed_item_id.

### Do I need to be logged in to reliancedigital.in?

No. It only uses pages of reliancedigital.in that are reachable without signing in.

### Does it change anything on reliancedigital.in, or only read data?

It makes changes on reliancedigital.in, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reliancedigital.in/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reliancedigital.in/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reliancedigital.in/remove_from_cart
