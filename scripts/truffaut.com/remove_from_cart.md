# Remove product from Truffaut cart

Automatically remove product from Truffaut cart on truffaut.com. Remove a product from the shopping cart of this browser on the Truffaut French store (truffaut.com), by its product id (as List Truffaut cart items returns it), whatever its quantity, as the cart page's delete link does: every line of it, or only the line of one offer id or one line id. Returns removed and the cart as it is after the removal, in the shape List Truffaut cart items gives. A product that is not in the cart gives removed false and the cart unchanged, not an error. Works as a guest, with no account.

- Site: truffaut.com
- Address: `reduck/truffaut.com/remove_from_cart`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/truffaut.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/truffaut.com/remove_from_cart
```

## Input

- `product` (string, required): Product id of a cart line, from List Truffaut cart items (for example 2063193).
- `lineId` (string, optional): Line id from List Truffaut cart items, to remove that line only.
- `offerId` (string, optional): Offer id of a cart line, to remove only that seller's line.

## Output

- `count` (integer, required): Units in the cart.
- `lines` (array, required)
- `total` (number, required): Items total in euros, taxes included, delivery not included.
- `removed` (boolean, required): False when nothing matched in the cart.
- `currency` (string, required)

## FAQ

### What does "Remove product from Truffaut cart" do?

Remove a product from the shopping cart of this browser on the Truffaut French store (truffaut.com), by its product id (as List Truffaut cart items returns it), whatever its quantity, as the cart page's delete link does: every line of it, or only the line of one offer id or one line id. Returns removed and the cart as it is after the removal, in the shape List Truffaut cart items gives. A product that is not in the cart gives removed false and the cart unchanged, not an error. Works as a guest, with no account.

### How do I automatically remove product from Truffaut cart on truffaut.com?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/remove_from_cart

### Is there a truffaut.com API to remove product from Truffaut cart?

You do not need one. "Remove product from Truffaut cart" drives the real truffaut.com pages in a browser, so it works whether or not truffaut.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: lineId, offerId.

### What does it return?

It returns count, lines, total, removed, currency.

### Do I need to be logged in to truffaut.com?

No. It only uses pages of truffaut.com that are reachable without signing in.

### Does it change anything on truffaut.com, or only read data?

It makes changes on truffaut.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/truffaut.com/remove_from_cart
