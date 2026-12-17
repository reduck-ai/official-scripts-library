# Remove item from TCL US store cart

Automatically remove item from TCL US store cart on tcl.com. Remove one line from the cart of this browser on the TCL US online store (us.tcl.com), no sign-in, whatever its quantity: by its item_id from list_cart_items or add_to_cart, or by variant id. It uses the line's own Remove button on the store's cart page. Returns whether the line was in the cart, the quantity removed, and what is left in the cart. A line that is not in the cart is reported as not present rather than failing.

- Site: tcl.com
- Address: `reduck/tcl.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tcl.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tcl.com/remove_from_cart
```

## Input

- `item_id` (string, optional): The line's item_id from list_cart_items (or line.key from add_to_cart). Give item_id or variant_id.
- `variant_id` (string, optional): Remove the cart line of this variant.

## Output

- `remaining` (array, required): The lines left in the cart.
- `cart_count` (integer, required): Total quantity left in the cart.
- `was_present` (boolean, required): Whether the line was in the cart before the call.
- `item_id` (string | null, optional): The line removed, or the item_id asked when it was not in the cart.
- `variant_id` (string | null, optional): Variant of the line.
- `removed_quantity` (integer | null, optional): Quantity of the line that was removed; null when it was not present.

## FAQ

### What does "Remove item from TCL US store cart" do?

Remove one line from the cart of this browser on the TCL US online store (us.tcl.com), no sign-in, whatever its quantity: by its item_id from list_cart_items or add_to_cart, or by variant id. It uses the line's own Remove button on the store's cart page. Returns whether the line was in the cart, the quantity removed, and what is left in the cart. A line that is not in the cart is reported as not present rather than failing.

### How do I automatically remove item from TCL US store cart on tcl.com?

Ask an AI agent connected to Reduck to run reduck/tcl.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/remove_from_cart

### Is there a tcl.com API to remove item from TCL US store cart?

You do not need one. "Remove item from TCL US store cart" drives the real tcl.com pages in a browser, so it works whether or not tcl.com offers an API for this.

### What information do I need to provide?

Optional: item_id, variant_id.

### What does it return?

It returns item_id, remaining, cart_count, variant_id, was_present, removed_quantity.

### Do I need to be logged in to tcl.com?

No. It only uses pages of tcl.com that are reachable without signing in.

### Does it change anything on tcl.com, or only read data?

It makes changes on tcl.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tcl.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tcl.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tcl.com/remove_from_cart
