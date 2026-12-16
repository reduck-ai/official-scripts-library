# Remove item from Skullcandy US cart

Automatically remove item from Skullcandy US cart on skullcandy.com. Remove one line from the cart of the browser on Skullcandy's US store (www.skullcandy.com), without signing in: the line of a variant id or of a line id, as add_to_cart and list_cart_items return them, through the cart page's own remove link. Returns the removed line and the cart after the removal (its lines, item count and subtotal in USD). A variant or line the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart.

- Site: skullcandy.com
- Address: `reduck/skullcandy.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/skullcandy.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/remove_from_cart
```

## Input

- `line_id` (string, optional): The store's id of the cart line (line_id from add_to_cart or list_cart_items).
- `variant_id` (string, optional): Variant id of the cart line to remove, e.g. 44879375761465.

## Output

- `items` (array, required): The cart lines after the removal.
- `subtotal` (number | null, required): In USD.
- `cart_count` (integer | null, required): Items left in the cart.
- `removed_line_id` (string | null, required)
- `removed_variant_id` (string | null, required)
- `removed_quantity` (integer | null, optional)

## FAQ

### What does "Remove item from Skullcandy US cart" do?

Remove one line from the cart of the browser on Skullcandy's US store (www.skullcandy.com), without signing in: the line of a variant id or of a line id, as add_to_cart and list_cart_items return them, through the cart page's own remove link. Returns the removed line and the cart after the removal (its lines, item count and subtotal in USD). A variant or line the cart does not hold fails with a user error. The cart lives in the browser that filled it: run it in the same browser as add_to_cart.

### How do I automatically remove item from Skullcandy US cart on skullcandy.com?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/remove_from_cart

### Is there a skullcandy.com API to remove item from Skullcandy US cart?

You do not need one. "Remove item from Skullcandy US cart" drives the real skullcandy.com pages in a browser, so it works whether or not skullcandy.com offers an API for this.

### What information do I need to provide?

Optional: line_id, variant_id.

### What does it return?

It returns items, subtotal, cart_count, removed_line_id, removed_quantity, removed_variant_id.

### Do I need to be logged in to skullcandy.com?

No. It only uses pages of skullcandy.com that are reachable without signing in.

### Does it change anything on skullcandy.com, or only read data?

It makes changes on skullcandy.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/skullcandy.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/skullcandy.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/skullcandy.com/remove_from_cart
