# Remove Electronic Express product from cart

Automatically remove Electronic Express product from cart on electronicexpress.com. Remove a product from the Electronic Express shopping cart of this browser (no sign-in needed) by its catalog id, whatever its quantity, and return what is left in the cart with the new totals. A product that is not in the cart is reported as not present rather than failing.

- Site: electronicexpress.com
- Address: `reduck/electronicexpress.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/electronicexpress.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/remove_from_cart
```

## Input

- `id` (string, required): The catalog id of the cart line to remove, as list_cart_items and add_to_cart return it.

## Output

- `id` (string, required)
- `remaining` (array, required)
- `was_present` (boolean, required)
- `currency` (string, optional)
- `subtotal` (number | null, optional)
- `item_count` (integer | null, optional)
- `order_total` (number | null, optional)
- `removed_quantity` (integer | null, optional)

## FAQ

### What does "Remove Electronic Express product from cart" do?

Remove a product from the Electronic Express shopping cart of this browser (no sign-in needed) by its catalog id, whatever its quantity, and return what is left in the cart with the new totals. A product that is not in the cart is reported as not present rather than failing.

### How do I automatically remove Electronic Express product from cart on electronicexpress.com?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/remove_from_cart

### Is there a electronicexpress.com API to remove Electronic Express product from cart?

You do not need one. "Remove Electronic Express product from cart" drives the real electronicexpress.com pages in a browser, so it works whether or not electronicexpress.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns id, currency, subtotal, remaining, item_count, order_total, was_present, removed_quantity.

### Do I need to be logged in to electronicexpress.com?

No. It only uses pages of electronicexpress.com that are reachable without signing in.

### Does it change anything on electronicexpress.com, or only read data?

It makes changes on electronicexpress.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/electronicexpress.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/electronicexpress.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/electronicexpress.com/remove_from_cart
