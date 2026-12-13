# Remove from Pioneer cart

Automatically remove from Pioneer cart on pioneerelectronics.com. Remove one line from this browser's cart on the Pioneer Electronics USA store (usa.pioneer), as a guest, by its line key (from list_cart_items or add_to_cart), with the remove button of the cart page. Returns the line removed and the cart after the removal: every line left, the item count and the subtotal in USD. A key that is not in the cart fails with a user error and removes nothing.

- Site: pioneerelectronics.com
- Address: `reduck/pioneerelectronics.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pioneerelectronics.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/remove_from_cart
```

## Input

- `key` (string, required): The key of the cart line to remove, as pioneerelectronics.com/list_cart_items or add_to_cart returns it (for example 43808168116277:79353312eba2f74e447be1fd37d688f6).

## Output

- `count` (integer, required): The number of items left in the cart.
- `lines` (array, required): Every line left in the cart.
- `removed` (object, required): The line as the cart held it before the removal.
- `currency` (string | null, optional)
- `subtotal` (number | null, optional): The cart total before shipping and tax, in currency.

## FAQ

### What does "Remove from Pioneer cart" do?

Remove one line from this browser's cart on the Pioneer Electronics USA store (usa.pioneer), as a guest, by its line key (from list_cart_items or add_to_cart), with the remove button of the cart page. Returns the line removed and the cart after the removal: every line left, the item count and the subtotal in USD. A key that is not in the cart fails with a user error and removes nothing.

### How do I automatically remove from Pioneer cart on pioneerelectronics.com?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/remove_from_cart

### Is there a pioneerelectronics.com API to remove from Pioneer cart?

You do not need one. "Remove from Pioneer cart" drives the real pioneerelectronics.com pages in a browser, so it works whether or not pioneerelectronics.com offers an API for this.

### What information do I need to provide?

Required: key.

### What does it return?

It returns count, lines, removed, currency, subtotal.

### Do I need to be logged in to pioneerelectronics.com?

No. It only uses pages of pioneerelectronics.com that are reachable without signing in.

### Does it change anything on pioneerelectronics.com, or only read data?

It makes changes on pioneerelectronics.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pioneerelectronics.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pioneerelectronics.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pioneerelectronics.com/remove_from_cart
