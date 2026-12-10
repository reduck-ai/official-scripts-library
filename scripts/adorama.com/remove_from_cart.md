# Remove a product from the Adorama cart

Automatically remove a product from the Adorama cart on adorama.com. Remove a product from the Adorama.com cart of this browser by its Adorama SKU (as List the Adorama cart items gives it), whatever its quantity, as the cart page's remove button does. Works signed out. Returns removed and the cart as it is after the removal, in the shape List the Adorama cart items gives. A SKU that is not in the cart gives removed false and the cart unchanged, not an error.

- Site: adorama.com
- Address: `reduck/adorama.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adorama.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adorama.com/remove_from_cart
```

## Input

- `sku` (string, required): Adorama SKU of the product to remove, as List the Adorama cart items gives it (for example CAR6M3). Case does not matter.

## Output

- `sku` (string, required): The SKU asked, in Adorama's upper case.
- `items` (array, required): The cart lines after the removal, in Adorama's order.
- `removed` (boolean, required): True when the product was in the cart and Adorama removed it; false when it was not in the cart (nothing changed).
- `cart_count` (integer, required): Number of items Adorama counts in the cart after the removal.
- `total` (number | null, optional): Order total in US dollars, before shipping and taxes when not calculated.
- `currency` (string, optional): USD.
- `messages` (array, optional): Messages Adorama shows on the cart.
- `subtotal` (number | null, optional): Subtotal in US dollars after the removal.
- `removed_line_ids` (array, optional): Adorama's ids of the cart lines removed.

## FAQ

### What does "Remove a product from the Adorama cart" do?

Remove a product from the Adorama.com cart of this browser by its Adorama SKU (as List the Adorama cart items gives it), whatever its quantity, as the cart page's remove button does. Works signed out. Returns removed and the cart as it is after the removal, in the shape List the Adorama cart items gives. A SKU that is not in the cart gives removed false and the cart unchanged, not an error.

### How do I automatically remove a product from the Adorama cart on adorama.com?

Ask an AI agent connected to Reduck to run reduck/adorama.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/remove_from_cart

### Is there a adorama.com API to remove a product from the Adorama cart?

You do not need one. "Remove a product from the Adorama cart" drives the real adorama.com pages in a browser, so it works whether or not adorama.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, items, total, removed, currency, messages, subtotal, cart_count, removed_line_ids.

### Do I need to be logged in to adorama.com?

No. It only uses pages of adorama.com that are reachable without signing in.

### Does it change anything on adorama.com, or only read data?

It makes changes on adorama.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adorama.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adorama.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adorama.com/remove_from_cart
