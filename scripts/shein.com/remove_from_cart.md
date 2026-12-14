# Remove item from SHEIN cart

Automatically remove item from SHEIN cart on shein.com. Removes one line from the SHEIN US (us.shein.com) cart of the browser (no sign-in needed), whatever its quantity, by the cart_id that List SHEIN cart items gives for it, as the cart page's delete button does. Returns removed: true, the line that was removed, and the cart after the removal in the shape List SHEIN cart items gives. A cart_id that is not in the cart gives removed: false and the cart unchanged, not an error.

- Site: shein.com
- Address: `reduck/shein.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shein.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shein.com/remove_from_cart
```

## Input

- `cart_id` (string, required): The SHEIN cart line id to remove, from List SHEIN cart items (cart_id) or Add SHEIN product to cart (line.cart_id), e.g. '39130598413'.

## Output

- `items` (array, required): The cart after the run, as List SHEIN cart items gives it.
- `removed` (boolean, required): True when SHEIN removed the line; false when the cart had no such line (nothing changed).
- `cart_count` (integer | null, required): Items in the cart after the run (sum of quantities), as SHEIN counts them.
- `removed_line` (object | null, optional): The line as the cart showed it before the removal; null when nothing was removed.

## FAQ

### What does "Remove item from SHEIN cart" do?

Removes one line from the SHEIN US (us.shein.com) cart of the browser (no sign-in needed), whatever its quantity, by the cart_id that List SHEIN cart items gives for it, as the cart page's delete button does. Returns removed: true, the line that was removed, and the cart after the removal in the shape List SHEIN cart items gives. A cart_id that is not in the cart gives removed: false and the cart unchanged, not an error.

### How do I automatically remove item from SHEIN cart on shein.com?

Ask an AI agent connected to Reduck to run reduck/shein.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/remove_from_cart

### Is there a shein.com API to remove item from SHEIN cart?

You do not need one. "Remove item from SHEIN cart" drives the real shein.com pages in a browser, so it works whether or not shein.com offers an API for this.

### What information do I need to provide?

Required: cart_id.

### What does it return?

It returns items, removed, cart_count, removed_line.

### Do I need to be logged in to shein.com?

No. It only uses pages of shein.com that are reachable without signing in.

### Does it change anything on shein.com, or only read data?

It makes changes on shein.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shein.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shein.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shein.com/remove_from_cart
