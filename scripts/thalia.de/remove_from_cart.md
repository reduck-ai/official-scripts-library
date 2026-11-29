# Remove a product from the Thalia cart

Automatically remove a product from the Thalia cart on thalia.de. Remove a product from the Thalia Germany (thalia.de) shopping cart of this browser by its product id or product link, whatever its quantity, and return what is left in the cart: each line with its line id, product id, offer id (always null), name, seller, quantity, unit price and line price in euros, plus the number of units and the value of the products. A product that is not in the cart is reported with removed false and the cart unchanged, not as a failure. Works as a guest, with no account.

- Site: thalia.de
- Address: `reduck/thalia.de/remove_from_cart`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thalia.de/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thalia.de/remove_from_cart
```

## Input

- `product` (string, required): Thalia product id (for example A1001406987, the productId of List Thalia cart items) or a thalia.de product page link.

## Output

- `count` (integer, required): Number of units in the cart.
- `lines` (array, required)
- `total` (number | null, required): Value of the products in the cart in euros, before shipping.
- `removed` (boolean, required): False when the product was not in the cart: then nothing changed.

## FAQ

### What does "Remove a product from the Thalia cart" do?

Remove a product from the Thalia Germany (thalia.de) shopping cart of this browser by its product id or product link, whatever its quantity, and return what is left in the cart: each line with its line id, product id, offer id (always null), name, seller, quantity, unit price and line price in euros, plus the number of units and the value of the products. A product that is not in the cart is reported with removed false and the cart unchanged, not as a failure. Works as a guest, with no account.

### How do I automatically remove a product from the Thalia cart on thalia.de?

Ask an AI agent connected to Reduck to run reduck/thalia.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/remove_from_cart

### Is there a thalia.de API to remove a product from the Thalia cart?

You do not need one. "Remove a product from the Thalia cart" drives the real thalia.de pages in a browser, so it works whether or not thalia.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns count, lines, total, removed.

### Do I need to be logged in to thalia.de?

No. It only uses pages of thalia.de that are reachable without signing in.

### Does it change anything on thalia.de, or only read data?

It makes changes on thalia.de, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thalia.de/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thalia.de/remove_from_cart
