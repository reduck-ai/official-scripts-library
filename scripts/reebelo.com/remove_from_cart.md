# Remove an item from the Reebelo cart

Automatically remove an item from the Reebelo cart on reebelo.com. Removes one item from the cart of the browser on Reebelo US (reebelo.com), by its SKU id (id from list_cart_items or add_to_cart), with the Remove button of its row on the cart page: all its units go, from every seller. Returns the item removed and the cart left (items, units, subtotal), in the shape of list_cart_items. Works without sign-in: the cart belongs to the browser. Throws a user error when the cart has no such SKU, and lists what it has.

- Site: reebelo.com
- Address: `reduck/reebelo.com/remove_from_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/reebelo.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/reebelo.com/remove_from_cart
```

## Input

- `id` (string, required): The SKU id (sku-…) of the item to remove, as list_cart_items or add_to_cart return it.

## Output

- `id` (string, required): The SKU id that was removed.
- `items` (array, required): The items left in the cart, one per SKU.
- `removed` (any, required): The item as the cart held it before the removal: all these units are gone.
- `currency` (string, required): The currency code, USD.
- `subtotal` (number | null, required): The subtotal of the cart left, in currency.
- `cart_count` (integer, required): The number of units left in the cart.

## FAQ

### What does "Remove an item from the Reebelo cart" do?

Removes one item from the cart of the browser on Reebelo US (reebelo.com), by its SKU id (id from list_cart_items or add_to_cart), with the Remove button of its row on the cart page: all its units go, from every seller. Returns the item removed and the cart left (items, units, subtotal), in the shape of list_cart_items. Works without sign-in: the cart belongs to the browser. Throws a user error when the cart has no such SKU, and lists what it has.

### How do I automatically remove an item from the Reebelo cart on reebelo.com?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/remove_from_cart

### Is there a reebelo.com API to remove an item from the Reebelo cart?

You do not need one. "Remove an item from the Reebelo cart" drives the real reebelo.com pages in a browser, so it works whether or not reebelo.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns id, items, removed, currency, subtotal, cart_count.

### Do I need to be logged in to reebelo.com?

No. It only uses pages of reebelo.com that are reachable without signing in.

### Does it change anything on reebelo.com, or only read data?

It makes changes on reebelo.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/reebelo.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/reebelo.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/reebelo.com/remove_from_cart
