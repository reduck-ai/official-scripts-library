# Remove from Garmin cart

Automatically remove from Garmin cart on garmin.com. Remove one line from the Garmin US shopping cart of this browser and see what is left.

- Site: garmin.com
- Address: `reduck/garmin.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to clean the cart after a review with the List Garmin cart items script. It removes the whole line, whatever its quantity. If the line changed since the review (part number, quantity or price) or is not in the cart, it removes nothing and the run fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/garmin.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/garmin.com/remove_from_cart
```

## Input

- `line_id` (string, required): The line_id of the line, from List Garmin cart items.
- `review_hash` (string, required): The review_hash of that line, from List Garmin cart items.

## Output

- `count` (integer, required)
- `lines` (array, required)
- `removed` (boolean, required)
- `subtotal` (number, required)
- `cart_id` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Remove from Garmin cart" do?

Remove one line from the Garmin US (buy.garmin.com) shopping cart of this browser, whatever its quantity, by its line id and the review_hash that List Garmin cart items gives for it, and return what is left. The review_hash makes sure the line is still the one that was reviewed (same part number, quantity and price): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error.

### How do I automatically remove from Garmin cart on garmin.com?

Ask an AI agent connected to Reduck to run reduck/garmin.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/remove_from_cart

### Is there a garmin.com API to remove from Garmin cart?

You do not need one. "Remove from Garmin cart" drives the real garmin.com pages in a browser, so it works whether or not garmin.com offers an API for this.

### What information do I need to provide?

Required: line_id, review_hash.

### What does it return?

It returns count, lines, cart_id, removed, currency, subtotal.

### Do I need to be logged in to garmin.com?

No. It only uses pages of garmin.com that are reachable without signing in.

### Does it change anything on garmin.com, or only read data?

It makes changes on garmin.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/garmin.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/garmin.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/garmin.com/remove_from_cart
