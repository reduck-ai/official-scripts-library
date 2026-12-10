# Remove Abt product from cart

Automatically remove Abt product from cart on abt.com. Remove one product from the browser's Abt (abt.com) cart, which needs no sign-in, by its product id (as List Abt cart items returns it): the whole line goes, whatever its quantity. Returns the removed line as it was, and the cart after the removal (its lines, unit count, subtotal, currency). A product that is not in the cart is refused, with the products the cart holds.

- Site: abt.com
- Address: `reduck/abt.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/remove_from_cart
```

## Input

- `product_id` (string, required): Abt product id of the cart line to remove, as list_cart_items returns it.

## Output

- `items` (array, required): The lines left in the cart.
- `removed` (object, required): The line as it was before the removal.
- `product_id` (string, required)
- `currency` (string | null, optional)
- `subtotal` (number | null, optional)
- `item_count` (integer | null, optional): Units left in the cart.
- `cart_item_id` (string | null, optional): The site's id of the removed cart line.

## FAQ

### What does "Remove Abt product from cart" do?

Remove one product from the browser's Abt (abt.com) cart, which needs no sign-in, by its product id (as List Abt cart items returns it): the whole line goes, whatever its quantity. Returns the removed line as it was, and the cart after the removal (its lines, unit count, subtotal, currency). A product that is not in the cart is refused, with the products the cart holds.

### How do I automatically remove Abt product from cart on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/remove_from_cart

### Is there a abt.com API to remove Abt product from cart?

You do not need one. "Remove Abt product from cart" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Required: product_id.

### What does it return?

It returns items, removed, currency, subtotal, item_count, product_id, cart_item_id.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It makes changes on abt.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/remove_from_cart
