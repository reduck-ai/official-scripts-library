# Remove Provantage product from cart

Automatically remove Provantage product from cart on provantage.com. Remove a product from the Provantage cart of the browser, which needs no sign-in, by its SKU, whatever its quantity, and return what is left in the cart (each line's SKU, name, unit price and quantity, the item count and the subtotal). A product that is not in the cart is reported as not present rather than failing.

- Site: provantage.com
- Address: `reduck/provantage.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/provantage.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/provantage.com/remove_from_cart
```

## Input

- `sku` (string, required): Provantage item code of the cart line to remove, e.g. BRTL06J (list_cart_items sku).

## Output

- `sku` (string, required): The SKU asked.
- `remaining` (array, required): The cart lines left after the removal, in page order.
- `was_present` (boolean, required): Whether the product was in the cart before the call.
- `currency` (string, optional): ISO currency code of the amounts, USD.
- `subtotal` (number | null, optional): Cart subtotal after the removal; null when the cart is empty.
- `cart_count` (integer | null, optional): Number of items left in the cart (0 when empty).
- `removed_quantity` (integer | null, optional): Quantity the line held before it was removed; null when it was not in the cart.

## FAQ

### What does "Remove Provantage product from cart" do?

Remove a product from the Provantage cart of the browser, which needs no sign-in, by its SKU, whatever its quantity, and return what is left in the cart (each line's SKU, name, unit price and quantity, the item count and the subtotal). A product that is not in the cart is reported as not present rather than failing.

### How do I automatically remove Provantage product from cart on provantage.com?

Ask an AI agent connected to Reduck to run reduck/provantage.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/remove_from_cart

### Is there a provantage.com API to remove Provantage product from cart?

You do not need one. "Remove Provantage product from cart" drives the real provantage.com pages in a browser, so it works whether or not provantage.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, currency, subtotal, remaining, cart_count, was_present, removed_quantity.

### Do I need to be logged in to provantage.com?

No. It only uses pages of provantage.com that are reachable without signing in.

### Does it change anything on provantage.com, or only read data?

It makes changes on provantage.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/provantage.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/provantage.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/provantage.com/remove_from_cart
