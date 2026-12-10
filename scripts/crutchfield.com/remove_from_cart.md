# Remove a product from the Crutchfield cart

Automatically remove a product from the Crutchfield cart on crutchfield.com. Remove a product from the Crutchfield.com cart of this browser by its item number (as List the Crutchfield cart items gives it), whatever its quantity, as the cart page's remove link does. Works signed out. Returns removed and the cart as it is after the removal, in the shape List the Crutchfield cart items gives. An item number that is not in the cart gives removed false and the cart unchanged, not an error.

- Site: crutchfield.com
- Address: `reduck/crutchfield.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crutchfield.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/remove_from_cart
```

## Input

- `sku` (string, required): Crutchfield item number of the product to remove, e.g. 109FLIP7RD. Case does not matter.

## Output

- `sku` (string, required): The item number asked, in upper case.
- `items` (array, required): The cart lines after the removal.
- `removed` (boolean, required): True when the product was in the cart and Crutchfield removed it; false when it was not in the cart (nothing changed).
- `total` (number | null, optional): Estimated total in US dollars after the removal.
- `currency` (string, optional): USD.
- `subtotal` (number | null, optional): Subtotal in US dollars after the removal.
- `removed_line_ids` (array, optional): Crutchfield's ids of the cart lines removed.

## FAQ

### What does "Remove a product from the Crutchfield cart" do?

Remove a product from the Crutchfield.com cart of this browser by its item number (as List the Crutchfield cart items gives it), whatever its quantity, as the cart page's remove link does. Works signed out. Returns removed and the cart as it is after the removal, in the shape List the Crutchfield cart items gives. An item number that is not in the cart gives removed false and the cart unchanged, not an error.

### How do I automatically remove a product from the Crutchfield cart on crutchfield.com?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/remove_from_cart

### Is there a crutchfield.com API to remove a product from the Crutchfield cart?

You do not need one. "Remove a product from the Crutchfield cart" drives the real crutchfield.com pages in a browser, so it works whether or not crutchfield.com offers an API for this.

### What information do I need to provide?

Required: sku.

### What does it return?

It returns sku, items, total, removed, currency, subtotal, removed_line_ids.

### Do I need to be logged in to crutchfield.com?

No. It only uses pages of crutchfield.com that are reachable without signing in.

### Does it change anything on crutchfield.com, or only read data?

It makes changes on crutchfield.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crutchfield.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crutchfield.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crutchfield.com/remove_from_cart
