# Remove from Focus Camera cart

Automatically remove from Focus Camera cart on focuscamera.com. Remove one line from this browser's Focus Camera (focuscamera.com) cart, whatever its quantity, with the cart page's own remove button, by the key and review_hash that List Focus Camera cart items (or Add to Focus Camera cart) gives for the line, and return what is left in the cart. No sign-in is needed: the cart lives with the browser. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and prices): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error that gives the line as it is now.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/remove_from_cart
```

## Input

- `key` (string, required): The line's key from List Focus Camera cart items.
- `review_hash` (string, required): The line's review_hash from List Focus Camera cart items.

## Output

- `count` (integer, required): The units left in the cart.
- `lines` (array, required)
- `removed_key` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart's subtotal after the removal.
- `removed_quantity` (integer, optional): The units the removed line held.
- `removed_variant_id` (string, optional)

## FAQ

### What does "Remove from Focus Camera cart" do?

Remove one line from this browser's Focus Camera (focuscamera.com) cart, whatever its quantity, with the cart page's own remove button, by the key and review_hash that List Focus Camera cart items (or Add to Focus Camera cart) gives for the line, and return what is left in the cart. No sign-in is needed: the cart lives with the browser. The review_hash makes sure the line is still the one that was reviewed (same variant, quantity and prices): when it changed, or the line is not in the cart, nothing is removed and the run fails with an error that gives the line as it is now.

### How do I automatically remove from Focus Camera cart on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/remove_from_cart

### Is there a focuscamera.com API to remove from Focus Camera cart?

You do not need one. "Remove from Focus Camera cart" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Required: key, review_hash.

### What does it return?

It returns count, lines, currency, subtotal, removed_key, removed_quantity, removed_variant_id.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It makes changes on focuscamera.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/remove_from_cart
