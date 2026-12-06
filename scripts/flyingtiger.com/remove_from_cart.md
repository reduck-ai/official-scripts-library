# Remove a line from the Flying Tiger cart

Automatically remove a line from the Flying Tiger cart on flyingtiger.com. Remove one line from your Flying Tiger Copenhagen cart and get the cart afterwards.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/remove_from_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the line id, as the list_cart_items script gives it. It removes the whole line, whatever the quantity. A line that is not in the cart is reported, not treated as an error. It changes the cart of this browser, as a guest. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/remove_from_cart
```

## Input

- `lineId` (string, required): The id of the line to remove (lineId in list_cart_items).

## Output

- `count` (integer, required)
- `lines` (array, required)
- `total` (number | null, required)
- `removed` (boolean, required): Whether the line was in the cart and is now removed.
- `currency` (string | null, required)

## FAQ

### What does "Remove a line from the Flying Tiger cart" do?

Remove one line from the Flying Tiger Copenhagen (flyingtiger.com) cart of this browser by its line id, whatever its quantity, and return the cart after the removal in the shape list_cart_items gives, with removed true. A line id that is not in the cart gives removed false and the cart without a change, not an error. Works as a guest, with no account.

### How do I automatically remove a line from the Flying Tiger cart on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/remove_from_cart

### Is there a flyingtiger.com API to remove a line from the Flying Tiger cart?

You do not need one. "Remove a line from the Flying Tiger cart" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Required: lineId.

### What does it return?

It returns count, lines, total, removed, currency.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It makes changes on flyingtiger.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/remove_from_cart
